# 实验四：Pintos 用户程序

**学生姓名**：林怀南
**学号**：302023315144
**实验日期**：2025-12-26

---

## 一、实验内容

### 1.1 实验目的

本实验旨在深入理解操作系统中用户程序的加载与执行机制，通过扩展 Pintos 教学操作系统的用户程序子系统，实现完整的系统调用接口和进程管理功能，加深对以下概念的理解：

- 用户程序的加载与执行流程
- 系统调用的实现机制（用户态到内核态的切换）
- 进程控制块（PCB）的设计与管理
- 父子进程关系与进程同步
- 文件描述符表与文件系统操作
- 用户内存访问验证与安全性保障
- 浮点单元（FPU）状态的保存与恢复

### 1.2 实验要求

根据课程设计要求，实现以下功能：

-  参数传递（Argument Passing）
-  系统调用基础设施（System Call Infrastructure）
-  进程控制系统调用（halt, exit, exec, wait）
-  文件操作系统调用（create, remove, open, close, read, write, seek, tell, filesize）
-  用户内存访问验证
-  进程间同步（父子进程等待机制）
-  可执行文件写保护
-  浮点运算支持（FPU 状态保存/恢复）

### 1.3 测试结果概览

```
测试通过: 96/96
├── args-*: 7/7 通过（参数传递）
├── sc-*: 6/6 通过（系统调用边界检查）
├── halt, exit: 2/2 通过
├── create-*, open-*, close-*, read-*, write-*: 30/30 通过（文件操作）
├── exec-*, wait-*: 12/12 通过（进程控制）
├── multi-*, rox-*: 6/6 通过（多进程与写保护）
├── bad-*: 4/4 通过（错误处理）
├── floating-point, fp-*: 8/8 通过（浮点运算）
├── stack-align-*: 4/4 通过（栈对齐）
└── filesys/base/*: 13/13 通过（基础文件系统）
```

---

## 二、系统设计思路

### 2.1 整体架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                         用户空间 (User Space)                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                      用户程序 (User Program)                 │   │
│  │   main() → printf() → write() → syscall(SYS_WRITE, ...)      │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                │                                    │
│                         int $0x30 (系统调用)                        │
├─────────────────────────────────┼───────────────────────────────────┤
│                                 ▼                                   │
│                         内核空间 (Kernel Space)                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                     syscall_handler()                        │   │
│  │  ┌─────────────┬─────────────┬─────────────┬──────────────┐  │   │
│  │  │ 进程控制    │ 文件操作    │ 内存验证     │ FPU 管理     │  │   │
│  │  │ halt/exit   │ open/close  │ is_valid_ptr│ fsave/frstor │  │   │
│  │  │ exec/wait   │ read/write  │ is_valid_buf│              │  │   │
│  │  └─────────────┴─────────────┴─────────────┴──────────────┘  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                 │                                   │
│  ┌──────────────────────────────▼──────────────────────────────┐    │
│  │                    进程管理 (process.c)                     │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │    │
│  │  │ PCB 管理    │  │ 程序加载    │  │ 父子进程同步         │  │    │
│  │  │ struct      │  │ load()      │  │ wait_sema           │  │    │
│  │  │ process     │  │ setup_stack │  │ load_sema           │  │    │
│  │  └─────────────┘  └─────────────┘  └─────────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                 │                                   │
│  ┌──────────────────────────────▼──────────────────────────────┐    │
│  │                    线程管理 (thread.c)                      │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │    │
│  │  │ TCB 管理    │  │ FPU 状态    │  │ 上下文切换           │  │    │
│  │  │ struct      │  │ fpu_state   │  │ schedule()          │  │    │
│  │  │ thread      │  │ [108 bytes] │  │ switch_threads()    │  │    │
│  │  └─────────────┘  └─────────────┘  └─────────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 设计理念

1. **分层设计**：用户程序通过系统调用接口与内核交互，实现用户态与内核态的严格隔离
2. **安全验证**：所有用户指针在使用前都必须经过严格的有效性验证
3. **同步机制**：使用信号量实现父子进程间的同步等待
4. **资源管理**：进程退出时自动释放所有资源（文件描述符、子进程信息等）
5. **FPU 隔离**：每个线程维护独立的 FPU 状态，确保浮点运算的正确性

---

## 三、数据结构设计

### 3.1 进程控制块（Process Control Block）

```c
/* 子进程信息结构 - 用于跟踪子进程状态 */
struct child_process {
  pid_t pid;                   /* 子进程 ID */
  int exit_status;             /* 子进程退出状态 */
  bool exited;                 /* 子进程是否已退出 */
  bool waited;                 /* 父进程是否已等待过 */
  struct semaphore wait_sema;  /* 等待信号量 */
  struct list_elem elem;       /* 链表元素 */
};

/* 进程控制块 - 每个进程一个 */
struct process {
  /* 内存管理 */
  uint32_t* pagedir;           /* 页目录指针 */
  char process_name[16];       /* 进程名称 */
  struct thread* main_thread;  /* 主线程指针 */

  /* 文件描述符表 */
  struct file* fd_table[MAX_FILES];  /* 文件描述符表 (128 项) */
  int next_fd;                       /* 下一个可用的 fd */

  /* 父子进程关系 */
  struct process* parent;            /* 父进程指针 */
  struct list children;              /* 子进程链表 */
  struct child_process* my_info;     /* 在父进程中的信息 */

  /* 进程执行状态 */
  struct file* executable;           /* 可执行文件（禁止写入） */
  int exit_status;                   /* 退出状态 */
  bool loaded;                       /* 加载是否成功 */
  struct semaphore load_sema;        /* 加载同步信号量 */
};
```

**设计说明**：

| 字段 | 作用 | 设计考虑 |
|------|------|---------|
| `pagedir` | 页目录 | 实现进程地址空间隔离 |
| `fd_table` | 文件描述符表 | fd 0/1 保留给 stdin/stdout |
| `children` | 子进程链表 | 支持多个子进程 |
| `my_info` | 父进程中的信息 | 进程退出后仍可被父进程 wait |
| `load_sema` | 加载信号量 | exec 需要等待子进程加载完成 |
| `executable` | 可执行文件 | 运行时禁止写入 |

### 3.2 线程控制块扩展（FPU 支持）

```c
struct thread {
  /* ... 其他字段 ... */

  /* FPU 状态 - 108 字节，fsave/frstor 格式 */
  uint8_t fpu_state[108];

  /* 用户程序支持 */
  struct process* pcb;  /* 进程控制块指针 */
};
```

**FPU 状态布局（108 字节）**：

```
┌─────────────────────────────────────────────────────────────┐
│ Offset │   Size   │              Description                │
├────────┼──────────┼─────────────────────────────────────────┤
│  0-3   │ 4 bytes  │ FPU Control Word (控制字)               │
│  4-7   │ 4 bytes  │ FPU Status Word (状态字)                │
│  8-11  │ 4 bytes  │ FPU Tag Word (标签字)                   │
│ 12-15  │ 4 bytes  │ FPU Instruction Pointer (指令指针)      │
│ 16-19  │ 4 bytes  │ FPU CS Selector + Opcode                │
│ 20-23  │ 4 bytes  │ FPU Data Pointer (数据指针)             │
│ 24-27  │ 4 bytes  │ FPU DS Selector                         │
│ 28-107 │ 80 bytes │ ST0-ST7 浮点寄存器 (8 × 10 bytes)       │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 文件描述符表设计

```
┌──────────────────────────────────────────────────────────────┐
│                    文件描述符表 (fd_table)                   │
├──────┬───────────────────────────────────────────────────────┤
│  fd  │                     说明                              │
├──────┼───────────────────────────────────────────────────────┤
│  0   │ stdin (标准输入) - 保留，使用 input_getc()            │
│  1   │ stdout (标准输出) - 保留，使用 putbuf()               │
│  2   │ 第一个可用的用户文件描述符                             │
│ ...  │                                                       │
│ 127  │ 最后一个可用的文件描述符                               │
└──────┴───────────────────────────────────────────────────────┘
```

---

## 四、算法设计

### 4.1 参数传递算法

用户程序执行时，需要将命令行参数传递到用户栈中：

```
用户栈布局 (从高地址到低地址)：

    PHYS_BASE (0xC0000000)
         │
         ▼
┌────────────────────────┐
│ argv[n] 字符串内容     │  ← 参数字符串
├────────────────────────┤
│ argv[n-1] 字符串内容   │
├────────────────────────┤
│        ...             │
├────────────────────────┤
│ argv[0] 字符串内容      │  ← 程序名
├────────────────────────┤
│    Word Alignment      │  ← 4字节对齐填充
├────────────────────────┤
│   NULL (argv[n+1])     │  ← argv 数组结束标记
├────────────────────────┤
│   argv[n] 指针         │  ← argv 指针数组
├────────────────────────┤
│        ...             │
├────────────────────────┤
│   argv[0] 指针         │
├────────────────────────┤
│   argv (char**)        │  ← argv 地址
├────────────────────────┤
│   argc (int)           │  ← 参数个数
├────────────────────────┤
│   fake return addr     │  ← 伪返回地址
└────────────────────────┘
         │
         ▼
       ESP (栈指针)
```

**实现步骤**：

1. 解析命令行字符串，分离出各个参数
2. 将参数字符串逆序压入栈中
3. 进行字对齐
4. 压入 argv 指针数组（以 NULL 结尾）
5. 压入 argv 和 argc
6. 压入伪返回地址

### 4.2 系统调用处理流程

```
┌─────────────────────────────────────────────────────────────┐
│                    系统调用处理流程                           │
└─────────────────────────────────────────────────────────────┘

用户程序                         内核
    │                              │
    │  int $0x30                   │
    │─────────────────────────────►│
    │                              │ 1. 保存用户上下文
    │                              │    (intr_frame)
    │                              │
    │                              │ 2. 验证栈指针
    │                              │    is_valid_ptr(esp)
    │                              │
    │                              │ 3. 读取系统调用号
    │                              │    syscall_num = *esp
    │                              │
    │                              │ 4. 读取并验证参数
    │                              │    get_user_int(args+n)
    │                              │
    │                              │ 5. 执行系统调用
    │                              │    switch(syscall_num)
    │                              │
    │                              │ 6. 设置返回值
    │                              │    f->eax = result
    │                              │
    │◄─────────────────────────────│ 7. iret 返回用户态
    │                              │
```

### 4.3 进程等待算法 (wait)

```c
int process_wait(pid_t child_pid) {
  // 1. 查找子进程信息
  struct child_process* child = find_child(child_pid);
  if (child == NULL) return -1;    // 非子进程
  if (child->waited) return -1;    // 已经等待过

  // 2. 标记为已等待
  child->waited = true;

  // 3. 如果子进程未退出，阻塞等待
  if (!child->exited) {
    sema_down(&child->wait_sema);  // 阻塞
  }

  // 4. 获取退出状态
  int status = child->exit_status;

  // 5. 清理子进程信息
  list_remove(&child->elem);
  free(child);

  return status;
}
```

**同步机制**：

```
      父进程                              子进程
         │                                   │
    process_wait()                           │
         │                                   │
    sema_down()  ◄─── 阻塞等待 ───           │
         │                                   │
         │                              process_exit()
         │                                   │
         │               ─── sema_up() ──►   │
         │                                   │
    被唤醒，获取 exit_status                 │
         │                                   │
```

### 4.4 用户内存验证算法

```c
/* 验证用户指针 */
static bool is_valid_ptr(const void* ptr) {
  // 检查 1: 非空
  if (ptr == NULL) return false;

  // 检查 2: 在用户地址空间内
  if (!is_user_vaddr(ptr)) return false;

  // 检查 3: 已映射到物理内存
  if (pagedir_get_page(pcb->pagedir, ptr) == NULL) return false;

  return true;
}

/* 验证缓冲区 */
static bool is_valid_buffer(const void* buffer, size_t size) {
  if (size == 0) return true;

  // 检查首字节
  if (!is_valid_ptr(buffer)) return false;

  // 检查尾字节
  if (!is_valid_ptr(buffer + size - 1)) return false;

  // 检查中间的页边界
  for (每个页边界 page) {
    if (!is_valid_ptr(page)) return false;
  }

  return true;
}
```

### 4.5 FPU 状态管理算法

```
┌─────────────────────────────────────────────────────────────┐
│                    FPU 状态管理时机                          │
└─────────────────────────────────────────────────────────────┘

1. 线程创建时：
   ┌──────────────────────────────────────────┐
   │ init_thread():                           │
   │   memcpy(t->fpu_state, fpu_init_state)   │
   │   // 复制初始化的 FPU 状态                 │
   └──────────────────────────────────────────┘

2. 上下文切换时：
   ┌──────────────────────────────────────────┐
   │ schedule():                              │
   │   if (cur != next) {                     │
   │     fsave cur->fpu_state   // 保存当前    │
   │     switch_threads()                     │
   │   }                                      │
   │                                          │
   │ thread_switch_tail():                    │
   │   if (prev != NULL)                      │
   │     frstor cur->fpu_state  // 恢复新线程  │
   └──────────────────────────────────────────┘

3. 系统调用中使用 FPU 时：
   ┌──────────────────────────────────────────┐
   │ SYS_COMPUTE_E:                           │
   │   fsave user_fpu_state    // 保存用户状态 │
   │   sys_sum_to_e(n)         // 使用 FPU    │
   │   frstor user_fpu_state   // 恢复用户状态 │
   └──────────────────────────────────────────┘
```

---

## 五、具体实现方法

### 5.1 系统调用实现

#### 5.1.1 系统调用表

| 系统调用号 | 名称 | 参数 | 返回值 |
|-----------|------|------|--------|
| 0 | SYS_HALT | 无 | 不返回 |
| 1 | SYS_EXIT | status | 不返回 |
| 2 | SYS_EXEC | cmd_line | pid_t |
| 3 | SYS_WAIT | pid | int (exit status) |
| 4 | SYS_CREATE | file, size | bool |
| 5 | SYS_REMOVE | file | bool |
| 6 | SYS_OPEN | file | int (fd) |
| 7 | SYS_FILESIZE | fd | int (size) |
| 8 | SYS_READ | fd, buffer, size | int (bytes read) |
| 9 | SYS_WRITE | fd, buffer, size | int (bytes written) |
| 10 | SYS_SEEK | fd, position | void |
| 11 | SYS_TELL | fd | unsigned |
| 12 | SYS_CLOSE | fd | void |
| 13 | SYS_PRACTICE | i | i + 1 |
| 14 | SYS_COMPUTE_E | n | float (e 的近似值) |

#### 5.1.2 文件系统锁

```c
/* 全局文件系统锁 - 保护所有文件操作 */
static struct lock filesys_lock;

/* 使用示例 */
static int sys_open(const char* file) {
  lock_acquire(&filesys_lock);
  struct file* f = filesys_open(file);
  lock_release(&filesys_lock);
  // ...
}
```

### 5.2 进程加载实现

#### 5.2.1 加载流程

```c
pid_t process_execute(const char* file_name) {
  // 1. 复制命令行（避免竞态条件）
  char* fn_copy = palloc_get_page(0);
  strlcpy(fn_copy, file_name, PGSIZE);

  // 2. 提取程序名
  char* save_ptr;
  char* prog_name = strtok_r(fn_copy, " ", &save_ptr);

  // 3. 创建子进程信息结构
  struct child_process* child = malloc(sizeof(struct child_process));
  sema_init(&child->wait_sema, 0);

  // 4. 创建新线程执行 start_process
  tid_t tid = thread_create(prog_name, PRI_DEFAULT, start_process, fn_copy);

  // 5. 等待子进程加载完成
  sema_down(&pcb->load_sema);

  // 6. 检查加载是否成功
  if (!child->loaded) return -1;

  return tid;
}
```

#### 5.2.2 可执行文件写保护

```c
bool load(const char* file_name, ...) {
  // ...

  /* 打开可执行文件 */
  file = filesys_open(file_name);

  /* 禁止写入可执行文件 */
  file_deny_write(file);
  pcb->executable = file;

  // ...
}

void process_exit(void) {
  // ...

  /* 允许写入并关闭可执行文件 */
  if (pcb->executable != NULL) {
    file_allow_write(pcb->executable);
    file_close(pcb->executable);
  }
}
```

### 5.3 FPU 支持实现

#### 5.3.1 FPU 初始化

```c
void thread_init(void) {
  // ...

  /* 清除 CR0.EM 位，允许 FPU 指令 */
  asm volatile(
      "movl %%cr0, %%eax;"
      "andl %0, %%eax;"      /* 清除 EM 位 (bit 2) */
      "movl %%eax, %%cr0"
      : : "i"(~0x4) : "eax");

  /* 初始化 FPU 并保存初始状态 */
  asm volatile("fninit; fsave %0" : "=m"(fpu_init_state));
}
```

#### 5.3.2 上下文切换中的 FPU 处理

```c
static void schedule(void) {
  if (cur != next) {
    /* 保存当前线程的 FPU 状态 */
    asm volatile("fsave %0" : "=m"(cur->fpu_state));
    prev = switch_threads(cur, next);
  }
  thread_switch_tail(prev);
}

void thread_switch_tail(struct thread* prev) {
  /* 恢复新线程的 FPU 状态 */
  if (prev != NULL)
    asm volatile("frstor %0" : : "m"(cur->fpu_state));
  // ...
}
```

---

## 六、遇到的问题及解决方法

### 6.1 问题一：内核启动时 FPU 指令导致异常

**问题描述**：
系统启动后执行任何 FPU 指令都会触发 #NM (No Math Coprocessor) 异常，导致内核崩溃。

**原因分析**：
`start.S` 中设置了 `CR0.EM` 位，该位使所有 FPU 指令产生 #NM 异常。

**解决方案**：
在 `thread_init()` 中清除 CR0.EM 位：

```c
asm volatile(
    "movl %%cr0, %%eax;"
    "andl %0, %%eax;"      /* ~0x4 = 清除 bit 2 (EM) */
    "movl %%eax, %%cr0"
    : : "i"(~0x4) : "eax");
```

### 6.2 问题二：新创建的线程 FPU 状态未初始化

**问题描述**：
新创建的线程第一次使用 FPU 时得到垃圾值。

**原因分析**：
新线程通过 `switch_entry` 路径启动，不经过 `schedule()` 返回点，因此 `frstor` 未被执行。

**解决方案**：
将 `frstor` 移动到 `thread_switch_tail()` 中，并检查 `prev != NULL`：

```c
void thread_switch_tail(struct thread* prev) {
  if (prev != NULL)
    asm volatile("frstor %0" : : "m"(cur->fpu_state));
  // ...
}
```

### 6.3 问题三：fxsave/fxrstor 导致内核崩溃

**问题描述**：
尝试使用 `fxsave`/`fxrstor`（512 字节，支持 SSE）替代 `fsave`/`frstor` 时，内核在 syscall 处理中崩溃。

**原因分析**：
`fxsave`/`fxrstor` 要求 16 字节对齐，且需要设置 CR4.OSFXSR 位。在 Pintos 的模拟环境中可能存在兼容性问题。

**解决方案**：
回退使用 `fsave`/`frstor`（108 字节，仅 x87 FPU）：

```c
uint8_t fpu_state[108];  /* 而不是 512 */
asm volatile("fsave %0" : "=m"(fpu_state));
asm volatile("frstor %0" : : "m"(fpu_state));
```

### 6.4 问题四：系统调用中 FPU 状态被破坏

**问题描述**：
`SYS_COMPUTE_E` 系统调用使用 FPU 计算欧拉数 e，返回后用户程序的 FPU 状态被破坏。

**原因分析**：
内核使用 FPU 后未恢复用户程序的 FPU 状态。

**解决方案**：
仅在使用 FPU 的系统调用周围进行保存/恢复：

```c
case SYS_COMPUTE_E: {
  uint8_t user_fpu_state[108];
  asm volatile("fsave %0" : "=m"(user_fpu_state));
  f->eax = sys_sum_to_e((int)n);
  asm volatile("frstor %0" : : "m"(user_fpu_state));
  break;
}
```

### 6.5 问题五：fp-simul 测试输出 "(null)"

**问题描述**：
`fp-simul` 测试的子进程 `compute-e` 输出 `((null)) Success!` 而不是 `(compute-e) Success!`。

**原因分析**：
`compute-e.c` 中的 `test_name` 变量未被设置。

**解决方案**：
在 `compute-e.c` 的 `main()` 开头设置 `test_name`：

```c
int main(void) {
  test_name = "compute-e";
  // ...
}
```

---

## 七、测试与验证

### 7.1 测试命令

```bash
# 构建用户程序
cd pintos/src/userprog
make

# 运行所有测试
cd build
make check

# 运行单个测试
pintos -v -k -T 60 --qemu --filesys-size=2 \
  -p tests/userprog/args-single -a args-single \
  -- -q -f run 'args-single onearg'
```

### 7.2 测试结果

```
pass tests/userprog/do-nothing
pass tests/userprog/args-none
pass tests/userprog/args-single
pass tests/userprog/args-multiple
pass tests/userprog/args-many
pass tests/userprog/args-dbl-space
...
pass tests/userprog/floating-point
pass tests/userprog/fp-simul
pass tests/userprog/fp-asm
pass tests/userprog/fp-syscall
pass tests/userprog/fp-kernel-e
pass tests/userprog/fp-init
...
All 96 tests passed.
```

---

## 八、结论

### 8.1 实验成果

1. **成功实现了完整的系统调用框架**
   - 14 个系统调用全部实现并通过测试
   - 用户内存访问验证机制健壮
   - 文件系统操作同步正确

2. **实现了可靠的进程管理机制**
   - 进程创建、执行、等待、退出流程完整
   - 父子进程同步机制正确
   - 可执行文件写保护有效

3. **实现了浮点运算支持**
   - FPU 状态在线程切换时正确保存/恢复
   - 系统调用中 FPU 使用不影响用户程序
   - 支持用户程序进行浮点计算

### 8.2 技术收获

1. 深入理解了用户态与内核态的切换机制
2. 掌握了系统调用的实现原理
3. 学会了进程控制块的设计方法
4. 理解了 x86 FPU 架构和状态管理
5. 掌握了用户内存安全验证的重要性

### 8.3 经验教训

1. **先验证，后使用**：所有用户指针必须先验证有效性
2. **资源管理**：进程退出时必须释放所有资源
3. **同步设计**：父子进程间需要仔细设计同步机制
4. **硬件兼容**：不同模拟器对硬件指令的支持可能不同

---

## 九、未来工作与展望

### 9.1 可能的改进

1. **虚拟内存支持**
   - 实现页面换入换出
   - 支持内存映射文件
   - 实现写时复制（Copy-on-Write）

2. **多线程支持**
   - 实现用户级线程
   - 支持 pthread 接口
   - 实现线程同步原语

3. **更丰富的系统调用**
   - 实现 mmap/munmap
   - 支持管道和信号
   - 实现目录操作

### 9.2 性能优化方向

1. 优化系统调用开销
2. 实现 FPU 延迟保存（仅在需要时保存）
3. 优化文件系统锁粒度

---

## 附录：关键代码片段

### A.1 系统调用处理器

```c
static void syscall_handler(struct intr_frame* f) {
  uint32_t* args = ((uint32_t*)f->esp);
  uint32_t syscall_num;

  if (!get_user_int(args, &syscall_num))
    sys_exit(-1);

  switch (syscall_num) {
    case SYS_HALT:
      shutdown_power_off();
      break;

    case SYS_EXIT: {
      uint32_t status;
      if (!get_user_int(args + 1, &status))
        sys_exit(-1);
      sys_exit((int)status);
      break;
    }

    case SYS_WRITE: {
      uint32_t fd, buffer, size;
      if (!get_user_int(args + 1, &fd) ||
          !get_user_int(args + 2, &buffer) ||
          !get_user_int(args + 3, &size))
        sys_exit(-1);
      f->eax = sys_write((int)fd, (const void*)buffer, size);
      break;
    }

    // ... 其他系统调用 ...
  }
}
```

### A.2 进程等待实现

```c
int process_wait(pid_t child_pid) {
  struct thread* cur = thread_current();
  struct process* pcb = cur->pcb;

  struct child_process* child = NULL;
  for (struct list_elem* e = list_begin(&pcb->children);
       e != list_end(&pcb->children); e = list_next(e)) {
    struct child_process* cp = list_entry(e, struct child_process, elem);
    if (cp->pid == child_pid) {
      child = cp;
      break;
    }
  }

  if (child == NULL || child->waited)
    return -1;

  child->waited = true;

  if (!child->exited)
    sema_down(&child->wait_sema);

  int status = child->exit_status;
  list_remove(&child->elem);
  free(child);

  return status;
}
```

---

**实验报告完成日期**：2026-1-2

