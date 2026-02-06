# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码仓库中工作时提供指导。

## 项目概述

这是一个基于 Pintos 的**浙江工业大学(ZJUT)操作系统课程设计项目**，Pintos 是一个用于 x86 架构的教学操作系统内核。本版本基于 Berkeley CS162 课程材料修改而来。

**重要提示**：不要参考或使用其他 Pintos 仓库的代码（如 Stanford CS140、PKU 等）。提交的代码必须与本代码基保持一致，否则不予成绩。

## 构建命令

### Pintos 内核（从 `nacl_OS_project/src/` 目录）

```bash
# 首先，将 utils 添加到 PATH（pintos 命令必需）
export PATH="$PATH:$(pwd)/utils"

# 构建所有子系统
make

# 构建特定子系统
cd threads && make
cd userprog && make
cd filesys && make

# 清理和格式化
make clean          # 清理构建产物
make format         # 应用 clang-format
make distclean      # 删除所有生成的文件
```

### Shell 项目（从 `nacl_OS_project/hw-shell/` 目录）

```bash
make                # 构建 shell 可执行文件
make clean          # 清理构建
./shell             # 运行 shell
./test.sh           # 运行基本测试
./comprehensive_test.sh  # 运行完整测试套件
```

## 运行测试

测试使用 `src/utils/` 中的 `pintos` Perl 脚本：

```bash
# 运行子系统的所有测试（从 build 目录）
cd threads/build && make check
cd userprog/build && make check

# 运行特定测试
../../utils/pintos -- run alarm-multiple
../../utils/pintos -- run priority-change

# 使用 GDB 调试（终端 1）
../../utils/pintos --gdb -- run <test-name>
# （终端 2）
gdb kernel.o
target remote localhost:1234
```

**注意**：在线判题系统（dev.etao.net）的测试用例是动态生成的，以防止硬编码答案。

## 核心架构

### 线程管理（`src/threads/`）

每个线程占用一个 4KB 页面：`struct thread` 位于基地址（偏移 0），内核栈位于顶部向下增长。

**关键常量**：
- 优先级：`PRI_MIN (0)` 到 `PRI_MAX (63)`，默认 `PRI_DEFAULT (31)`
- 状态：`THREAD_RUNNING`、`THREAD_READY`、`THREAD_BLOCKED`、`THREAD_DYING`
- 魔数用于检测栈溢出

**调度策略**（定义在 `thread.h`）：
- `SCHED_FIFO` - 先进先出
- `SCHED_PRIO` - 严格优先级调度（带轮转）
- `SCHED_MLFQS` - 多级反馈队列调度器（64 个队列）

### 同步原语（`src/threads/synch.c`）

- **信号量(Semaphore)**：计数信号量，带等待者列表
- **锁(Lock)**：基于二进制信号量的互斥锁（跟踪持有者）
- **条件变量(Condition variable)**：管程风格的同步
- **读写锁(Readers-writers lock)**：支持并发读者，排他写者

### 用户程序（`src/userprog/`）

- `process.h` 中的 `struct process`：页目录，最多 127 个线程，8MB 栈
- `syscall.c` 中的系统调用：参数传递、进程控制、文件操作

### 内存管理（`src/threads/`）

- `palloc.c` - 物理页面分配器（4KB 页面）
- `malloc.c` - 内核堆分配器
- 独立的用户/内核内存池

### 内核工具库（`src/lib/kernel/`）

- `list.c/h` - 侵入式双向链表（到处使用）
- `hash.c/h` - 带链接的哈希表
- `bitmap.c/h` - 位数组操作

## 关键模式

### 侵入式链表

```c
// 链表是侵入式的 - 元素包含 list_elem，而不是相反
list_push_back(&ready_list, &thread->elem);
struct thread *t = list_entry(elem, struct thread, elem);

// 迭代模式
for (struct list_elem *e = list_begin(&my_list);
     e != list_end(&my_list);
     e = list_next(e)) {
    struct thread *t = list_entry(e, struct thread, elem);
}
```

### 中断处理

```c
// 始终保存和恢复中断级别
enum intr_level old_level = intr_disable();
// ... 修改调度器状态 ...
intr_set_level(old_level);

// 禁用中断时不要睡眠
```

## 常见陷阱

- **栈溢出**：保持 `struct thread` 小于 1KB，避免大型局部变量
- **优先级反转**：使用锁时需实现优先级捐赠
- **PATH 未设置**：必须将 `src/utils` 添加到 PATH 才能使用 pintos 命令
- **代码基错误**：错误 "no rules to make target 'tests/threads/priority-starve.o'" 表示使用了错误的仓库

## 课程实验

1. **实验一**：开发工具（gcc、make、gdb、git）
2. **实验二**：Shell 实现（cd、pwd、I/O 重定向、信号处理）
3. **实验三**：Pintos 线程 - 优先级调度、MLFQS
4. **实验四**：Pintos 用户程序 - 参数传递、系统调用
5. **实验五**：Pintos 文件系统 - 缓冲区缓存、目录操作
6. **实验六**：Pintos 虚拟内存 - 页面错误、交换

**成绩评定**：50% 在线判题（dev.etao.net）+ 40% 设计报告 + 10% 口头答辩

**及格**：完成实验二或实验三
**良好（80-89）**：完成实验二 + 实验四
**优秀（90+）**：完成 {实验三、实验四、实验五、实验六} 中的 2 个或以上

## 关键文件

**核心内核**：`threads/thread.c`、`threads/synch.c`、`threads/switch.S`、`threads/init.c`
**用户程序**：`userprog/process.c`、`userprog/syscall.c`、`userprog/exception.c`
**文件系统**：`filesys/inode.c`、`filesys/file.c`、`filesys/directory.c`
**设备驱动**：`devices/timer.c`、`devices/ide.c`、`devices/block.c`

## 在线判题系统

- 判题系统：**dev.etao.net**
- 文档网站：**docs.etao.net**
- Git 仓库：**gitlab.etao.net**
- 测试用例是动态生成的
- 必须先通过在线判题才能提交到学习通
