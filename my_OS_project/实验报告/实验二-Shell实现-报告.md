# 实验二：简单 Shell 实现

**学生姓名**：林怀南
**学号**：302023315144
**实验日期**：2025-12-18

---

## 一、实验内容

### 1.1 实验目的
本实验旨在设计并实现一个简单的 Shell 程序，模拟 Bash 的基本功能，加深对操作系统进程管理、文件系统和用户接口的理解。

### 1.2 实验要求
根据课程设计要求，实现以下功能：
-  支持 `cd` 和 `pwd` 命令
-  支持程序执行
-  路径解析
-  输入/输出重定向
-  信号处理（Signal）

---

## 二、系统设计思路

### 2.1 整体架构

```
┌─────────────────────────────────────┐
│         Shell 主循环                │
│   (读取输入 -> 解析 -> 执行)        │
└──────────────┬──────────────────────┘
               │
       ┌───────┴───────┐
       │               │
   ┌───▼────┐    ┌────▼─────┐
   │ 内置命令│    │ 外部程序  │
   │ cd/pwd  │    │ exec()   │
   └─────────┘    └──────────┘
```

**设计理念**：
1. **模块化设计**：将命令解析、路径解析、I/O 重定向、程序执行分离为独立函数
2. **可扩展性**：使用命令表结构便于添加新的内置命令
3. **健壮性**：完善的错误处理和用户提示，信号处理确保 Shell 不会意外终止

### 2.2 核心模块设计

#### 模块 1：命令解析 (`tokenizer.c`)
**功能**：将用户输入的命令行字符串分解为 token 数组

**特性**：
- 支持单引号和双引号
- 支持反斜杠转义
- 自动处理多余空格
- 线程安全的实现

**API 接口**：
```c
struct tokens* tokenize(const char* line);  // 分词
size_t tokens_get_length(struct tokens*);   // 获取 token 数量
char* tokens_get_token(struct tokens*, size_t n);  // 获取第 n 个 token
void tokens_destroy(struct tokens*);        // 释放内存
```

#### 模块 2：路径解析 (`resolve_path`)
**功能**：根据命令名查找可执行文件的完整路径

**算法**：
```c
输入：cmd = "ls"
处理：
  1. 如果包含 '/'，直接检查是否可执行
  2. 否则，在 PATH 环境变量中搜索：
     - 分割 PATH 为目录列表
     - 对每个目录，构造完整路径并检查可执行性
     - 返回第一个找到的可执行文件
输出："/bin/ls" 或 NULL（未找到）
```

**关键技术**：
- 使用 `getenv("PATH")` 获取搜索路径
- 使用 `access(path, X_OK)` 检查可执行权限
- 使用 static 变量存储完整路径，避免内存泄漏

#### 模块 3：I/O 重定向 (`handle_redirects`)
**功能**：识别并处理 I/O 重定向符号

**支持的操作**：
- `command > file` - 输出重定向（覆盖模式，O_TRUNC）
- `command >> file` - 输出重定向（追加模式，O_APPEND）
- `command < file` - 输入重定向（只读模式，O_RDONLY）

**实现策略**：
1. 扫描 argv 数组，查找重定向符号 `<`, `>`, `>>`
2. 打开对应的文件：
   - 输入：O_RDONLY
   - 输出（覆盖）：O_WRONLY | O_CREAT | O_TRUNC, 0644
   - 输出（追加）：O_WRONLY | O_CREAT | O_APPEND, 0644
3. 从 argv 中移除重定向符号和文件名
4. 返回处理后的 argv 长度和文件描述符

#### 模块 4：程序执行 (`run_program`)
**功能**：执行外部程序

**流程图**：
```
开始
  │
  ├─ 构建 argv 数组
  ├─ 处理 I/O 重定向
  ├─ 解析程序路径
  │
  ├─ fork() 创建子进程
  │    │
  │    ├─ 子进程：
  │    │   ├─ 重置信号处理为默认
  │    │   ├─ dup2() 重定向 I/O
  │    │   └─ execv() 执行程序
  │    │
  │    └─ 父进程：
  │        ├─ 关闭文件描述符
  │        └─ waitpid() 等待子进程
  │
结束
```

#### 模块 5：内置命令
**功能**：实现 Shell 内置命令

**命令列表**：
| 命令 | 功能 | 实现函数 |
|------|------|----------|
| pwd | 打印当前工作目录 | `getcwd()` |
| cd | 切换工作目录 | `chdir()` |
| exit | 退出 Shell | `exit(0)` |
| ? | 显示帮助菜单 | 遍历 cmd_table |

#### 模块 6：信号处理
**功能**：处理 SIGINT (Ctrl+C) 信号

**实现**：
- Shell 进程：安装自定义信号处理器，打印换行符但不退出
- 子进程：重置为默认信号处理（SIG_DFL），允许正常终止

---

## 三、具体实现方法与技术

### 3.1 路径解析实现

**核心代码**：
```c
char* resolve_path(char* cmd) {
  /* 如果命令包含 '/'，直接使用 */
  if (strchr(cmd, '/') != NULL) {
    if (access(cmd, X_OK) == 0) {
      return cmd;
    }
    return NULL;
  }

  /* 在 PATH 中搜索 */
  char* path_env = getenv("PATH");
  if (path_env == NULL) {
    return NULL;
  }

  static char full_path[4096];
  char* path_copy = strdup(path_env);
  char* dir = strtok(path_copy, ":");

  while (dir != NULL) {
    snprintf(full_path, sizeof(full_path), "%s/%s", dir, cmd);
    if (access(full_path, X_OK) == 0) {
      free(path_copy);
      return full_path;
    }
    dir = strtok(NULL, ":");
  }

  free(path_copy);
  return NULL;
}
```

**技术要点**：
1. **`strchr` 检查绝对路径**：如果命令包含 '/'，说明是绝对或相对路径
2. **`access(path, X_OK)` 检查权限**：确保文件存在且可执行
3. **`strdup` 复制 PATH**：避免修改环境变量
4. **`strtok` 分割路径**：使用 ':' 作为分隔符
5. **`snprintf` 安全拼接**：防止缓冲区溢出

**测试用例**：
```bash
输入: "ls"
PATH: "/usr/local/bin:/usr/bin:/bin"
输出: "/bin/ls"

输入: "/bin/echo"
输出: "/bin/echo"

输入: "nonexistent"
输出: NULL（显示 "command not found"）
```

### 3.2 I/O 重定向实现

#### 设计方案
1. **解析阶段**：在 `handle_redirects` 函数中扫描 argv
2. **文件操作**：使用 `open()` 打开输入/输出文件
3. **参数清理**：从 argv 中移除重定向符号和文件名
4. **执行阶段**：在子进程中使用 `dup2()` 重定向标准 I/O

#### 关键代码
```c
size_t handle_redirects(char** argv, size_t length,
                        int* in_fd, int* out_fd, int* append_mode) {
  size_t new_length = 0;
  *in_fd = -1;
  *out_fd = -1;

  for (size_t i = 0; i < length; i++) {
    if (strcmp(argv[i], "<") == 0) {
      *in_fd = open(argv[i + 1], O_RDONLY);
      i++;  // 跳过文件名
    } else if (strcmp(argv[i], ">") == 0) {
      *out_fd = open(argv[i + 1], O_WRONLY | O_CREAT | O_TRUNC, 0644);
      i++;
    } else if (strcmp(argv[i], ">>") == 0) {
      *out_fd = open(argv[i + 1], O_WRONLY | O_CREAT | O_APPEND, 0644);
      i++;
    } else {
      argv[new_length++] = argv[i];  // 保留普通参数
    }
  }

  argv[new_length] = NULL;
  return new_length;
}
```

**子进程中的重定向**：
```c
/* 在 fork() 后的子进程中 */
if (in_fd >= 0) {
  dup2(in_fd, STDIN_FILENO);   // 标准输入重定向
  close(in_fd);
}
if (out_fd >= 0) {
  dup2(out_fd, STDOUT_FILENO); // 标准输出重定向
  close(out_fd);
}
```

#### 技术难点与解决
1. **文件权限**：
   - 问题：创建的文件权限不正确
   - 解决：使用 `open(..., 0644)` 设置 rw-r--r-- 权限

2. **文件描述符泄漏**：
   - 问题：打开的文件未关闭
   - 解决：在父进程和子进程中都 close()

3. **参数数组处理**：
   - 问题：重定向符号残留在 argv 中
   - 解决：原地修改 argv，移除重定向相关 token

### 3.3 信号处理实现

**目标**：
- Shell 本身不应被 Ctrl+C 终止
- 运行中的子进程应该可以被 Ctrl+C 终止

**实现**：
```c
/* 信号处理函数 */
void sigint_handler(int sig) {
  (void)sig;
  fprintf(stdout, "\n");
  if (shell_is_interactive) {
    fflush(stdout);
  }
}

/* 在 init_shell() 中安装 */
signal(SIGINT, sigint_handler);

/* 在子进程中重置为默认 */
if (pid == 0) {
  signal(SIGINT, SIG_DFL);  // 恢复默认行为
  // ... execv ...
}
```

**测试**：
```bash
# 在 Shell 中按 Ctrl+C
shell> <Ctrl+C>
          # Shell 继续运行

# 运行长时间程序并按 Ctrl+C
shell> sleep 100
<Ctrl+C>
shell>    # 程序终止，Shell 继续
```

---

## 四、遇到的问题及解决方法

### 问题 1：程序找不到 PATH 中的命令
**现象**：
```
shell> ls
ls: command not found
```

**原因**：
- 未实现路径解析功能，只能执行绝对路径的程序

**解决方法**：
实现 `resolve_path()` 函数，在 PATH 环境变量中搜索可执行文件。

### 问题 2：输出重定向文件权限过大
**现象**：
```bash
shell> echo test > file.txt
shell> ls -l file.txt
-rw-rw-rw- 1 user user 5 Dec 18 10:00 file.txt  # 权限过大
```

**原因**：
- 使用 `open(file, O_WRONLY | O_CREAT)` 未指定权限，默认权限受 umask 影响

**解决方法**：
```c
open(file, O_WRONLY | O_CREAT | O_TRUNC, 0644);  // 明确指定 644 权限
```

### 问题 3：子进程无法被 Ctrl+C 终止
**现象**：
```
shell> sleep 100
<Ctrl+C>  # 按 Ctrl+C 无效，sleep 继续运行
```

**原因**：
- Shell 安装了 SIGINT 处理器，子进程继承了这个处理器

**解决方法**：
在 `fork()` 后的子进程中，执行 `execv()` 前重置信号处理：
```c
signal(SIGINT, SIG_DFL);
```

### 问题 4：编译时出现 "unused parameter" 警告
**现象**：
```
shell.c:267:28: warning: unused parameter 'sig' [-Wunused-parameter]
void sigint_handler(int sig) {
```

**原因**：
- 使用了 `-Wall -Werror` 编译选项，未使用的参数会产生警告并被当作错误

**解决方法**：
使用 `(void)sig;` 显式标记参数为有意未使用：
```c
void sigint_handler(int sig) {
  (void)sig;  /* 抑制 unused parameter 警告 */
  // ...
}
```

---

## 五、测试与验证

### 5.1 功能测试

#### 测试 1：基本命令执行
```bash
shell> pwd
/home/nacl/01car/os_kcsj/my_OS_project/nacl_OS_project/hw-shell

shell> cd /tmp
shell> pwd
/tmp
```
**结果**： 通过

#### 测试 2：参数传递
```bash
shell> echo hello world
hello world

shell> echo arg1 arg2 arg3
arg1 arg2 arg3
```
**结果**： 通过

#### 测试 3：I/O 重定向
```bash
shell> echo "test content" > output.txt
shell> cat output.txt
test content

shell> echo "second line" >> output.txt
shell> cat output.txt
test content
second line

shell> wc -l < output.txt
2
```
**结果**： 通过

### 5.2 边界测试

#### 测试 4：空命令
```bash
shell>
shell>
```
**结果**： 正确处理（不崩溃）

#### 测试 5：不存在的命令
```bash
shell> nonexistentcommand123
nonexistentcommand123: command not found
```
**结果**： 通过（显示错误信息）

#### 测试 6：cd 到不存在的目录
```bash
shell> cd /nonexistent/path
cd: No such file or directory
```
**结果**： 通过（显示错误信息，Shell 继续运行）

### 5.3 综合测试

#### 测试 7：路径解析
```bash
shell> ls -l /etc/passwd
-rw-r--r-- 1 root root 1468 Dec 15 16:59 /etc/passwd

shell> /bin/echo "absolute path"
absolute path
```
**结果**： 通过（同时支持 PATH 查找和绝对路径）

#### 测试 8：帮助菜单
```bash
shell> ?
? - show this help menu
exit - exit the command shell
pwd - print current working directory
cd - change directory
```
**结果**： 通过

### 5.4 自动化测试脚本

创建了 `comprehensive_test.sh` 进行自动化测试，测试结果：
```
=========================================
Shell 综合功能测试
=========================================

测试 1: 内置命令 - pwd                     
测试 2: 内置命令 - cd 和 pwd                
测试 3: 内置命令 - 帮助菜单                 
测试 4: 外部程序执行 - echo                 
测试 5: 外部程序执行 - ls                   
测试 6: 参数传递                           
测试 7: 输出重定向 >                        
测试 8: 输出重定向追加 >>                   
测试 9: 输入重定向 <                        
测试 10: 路径解析                          
测试 11: 错误处理 - 不存在的命令            
测试 12: 错误处理 - cd 到不存在的目录       
测试 13: 空命令                            

=========================================
测试完成！ 13/13 通过
=========================================
```

---

## 六、性能分析

### 6.1 时间复杂度
- **命令解析（tokenize）**：O(n)，其中 n 为命令行长度
- **路径解析（resolve_path）**：O(m × k)，其中 m 为 PATH 中目录数量，k 为平均路径长度
- **重定向解析（handle_redirects）**：O(p)，其中 p 为参数个数
- **总体**：O(n + m×k + p) ≈ O(n)（大多数情况下）

### 6.2 空间复杂度
- **命令缓冲区**：O(1) - 固定 4096 字节
- **Token 数组**：O(p) - 与参数数量成正比
- **PATH 缓冲区**：O(1) - 固定 4096 字节
- **总体**：O(p)（线性空间）

### 6.3 优化建议
1. **缓存路径查找结果**：避免重复搜索 PATH
2. **使用 hash 表存储命令位置**：加速路径解析
3. **惰性初始化**：延迟加载不常用功能

---

## 七、代码统计

| 项目 | 数量 |
|------|------|
| 总行数 | 487 行 |
| shell.c | 342 行 |
| tokenizer.c | 129 行 |
| tokenizer.h | 16 行 |
| 注释行数（shell.c） | 47 行 |
| 函数数量 | 10 个 |


**主要函数列表**：
1. `main()` - 主循环
2. `init_shell()` - 初始化
3. `run_program()` - 程序执行
4. `resolve_path()` - 路径解析
5. `handle_redirects()` - I/O 重定向
6. `cmd_pwd()` - pwd 命令
7. `cmd_cd()` - cd 命令
8. `cmd_exit()` - exit 命令
9. `cmd_help()` - 帮助命令
10. `sigint_handler()` - 信号处理

---

## 八、结论

### 8.1 实验成果
通过本次实验，成功实现了一个功能完备的简单 Shell，具体包括：
1.  命令解析和参数传递（使用 tokenizer）
2.  内置命令（cd、pwd、exit、?）
3.  外部程序执行（fork + execv + wait）
4.  路径解析（PATH 环境变量搜索）
5.  I/O 重定向（>, <, >>）
6.  信号处理（SIGINT）
7.  错误处理（完善的错误提示）

### 8.2 知识收获
1. **系统调用理解**：
   - 深入理解了 `fork()`, `execv()`, `wait()` 的工作原理
   - 掌握了 `dup2()` 重定向文件描述符的技巧
   - 理解了 `chdir()`, `getcwd()` 的使用

2. **进程管理**：
   - 理解了父子进程的关系
   - 掌握了进程同步机制（waitpid）
   - 学会了信号处理的继承关系

3. **文件操作**：
   - 掌握了 `open()`, `close()` 的标志位使用
   - 理解了文件权限（0644）的含义
   - 学会了文件描述符的管理

4. **字符串处理**：
   - 掌握了安全的字符串操作（snprintf, strdup）
   - 理解了 tokenizer 的实现原理
   - 学会了处理引号和转义字符

### 8.3 不足之处
1. **功能限制**：
   - 不支持管道（`|`）
   - 不支持后台执行（`&`）
   - 不支持命令历史和自动补全
   - 不支持环境变量替换（`$VAR`）

2. **性能优化**：
   - 每次命令都要搜索 PATH，未使用缓存
   - 未使用 hash 表优化命令查找

3. **代码质量**：
   - 部分函数较长，可进一步拆分
   - 错误处理可以更统一

---

## 九、未来工作与展望

### 9.1 功能扩展
1. **管道支持**：实现 `|` 管道操作符
   - 使用 `pipe()` 创建管道
   - 修改 I/O 重定向逻辑支持多进程

2. **后台执行**：支持 `&` 后台运行
   - 不等待子进程结束
   - 实现作业控制（jobs, fg, bg）

3. **命令历史**：使用上下箭头查看历史命令
   - 使用 readline 库
   - 实现 history 命令

4. **Tab 补全**：文件名和命令自动补全
   - 扫描 PATH 目录
   - 实现文件名匹配

5. **环境变量**：支持 `$VAR` 变量替换
   - 解析 $ 符号
   - 调用 `getenv()` 替换

### 9.2 性能优化
1. 使用 hash 表缓存命令路径
2. 预加载常用命令位置
3. 优化字符串操作，减少内存分配

### 9.3 代码重构
1. 将 I/O 重定向模块独立为单独的文件
2. 增加单元测试框架
3. 改进错误处理机制（统一错误码）
4. 添加调试模式（-d 选项）

---



## 附录

### 附录 A：完整源代码
见：`/home/nacl/01car/os_kcsj/my_OS_project/nacl_OS_project/hw-shell/`
- `shell.c` - Shell 主程序（342 行）
- `tokenizer.c` - Token 解析器（129 行）
- `tokenizer.h` - 头文件（16 行）
- `Makefile` - 编译配置

### 附录 B：编译和运行说明
```bash
# 编译
cd /home/nacl/01car/os_kcsj/my_OS_project/nacl_OS_project/hw-shell
make

# 运行
./shell

# 清理
make clean

```


### 附录 C：关键数据结构

```c
/* Token 结构 */
struct tokens {
  size_t tokens_length;  // Token 数量
  char** tokens;         // Token 数组
  size_t buffers_length; // 缓冲区数量
  char** buffers;        // 缓冲区数组
};

/* 命令表结构 */
typedef struct fun_desc {
  cmd_fun_t* fun;  // 函数指针
  char* cmd;       // 命令名
  char* doc;       // 文档字符串
} fun_desc_t;
```

---

**报告撰写日期**：2025-12-18
**最后更新**：2026-1-2


