# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **ZJUT OS Design course project** based on Pintos, an educational operating system kernel for x86 architecture. Modified from Berkeley CS162 course materials for ZJUT (Zhejiang University of Technology) Operating Systems Course Design (操作系统课程设计).

**CRITICAL**: Do not reference or use code from other Pintos repositories (Stanford CS140, PKU, etc.). Submissions must use this specific code base or will receive no grade.

## Build Commands

### Pintos Kernel (from `nacl_OS_project/src/`)

```bash
# First, add utils to PATH (required for pintos command)
export PATH="$PATH:$(pwd)/utils"

# Build all subsystems
make

# Build specific subsystem
cd threads && make
cd userprog && make
cd filesys && make

# Clean and format
make clean          # Remove build artifacts
make format         # Apply clang-format
make distclean      # Remove all generated files
```

### Shell Project (from `nacl_OS_project/hw-shell/`)

```bash
make                # Build shell executable
make clean          # Clean build
./shell             # Run the shell
./test.sh           # Run basic tests
./comprehensive_test.sh  # Run full test suite
```

## Running Tests

Tests use the `pintos` Perl script from `src/utils/`:

```bash
# Run all tests for a subsystem (from build directory)
cd threads/build && make check
cd userprog/build && make check

# Run specific test
../../utils/pintos -- run alarm-multiple
../../utils/pintos -- run priority-change

# Debug with GDB (Terminal 1)
../../utils/pintos --gdb -- run <test-name>
# (Terminal 2)
gdb kernel.o
target remote localhost:1234
```

**Note**: Tests are dynamically generated on the online judge (dev.etao.net) to prevent hardcoded answers.

## Core Architecture

### Thread Management (`src/threads/`)

Each thread occupies a 4KB page: `struct thread` at base (offset 0), kernel stack at top growing downward.

**Key constants**:
- Priority: `PRI_MIN (0)` to `PRI_MAX (63)`, default `PRI_DEFAULT (31)`
- States: `THREAD_RUNNING`, `THREAD_READY`, `THREAD_BLOCKED`, `THREAD_DYING`
- Magic number at offset detects stack overflow

**Scheduling policies** (in `thread.h`):
- `SCHED_FIFO` - First-in, first-out
- `SCHED_PRIO` - Strict priority with round-robin
- `SCHED_MLFQS` - Multi-level Feedback Queue (64 queues)

### Synchronization (`src/threads/synch.c`)

- **Semaphore**: Counting semaphore with waiter list
- **Lock**: Binary semaphore mutex (tracks holder)
- **Condition variable**: Monitor-style synchronization
- **Readers-writers lock**: Concurrent readers, exclusive writers

### User Programs (`src/userprog/`)

- `struct process` in `process.h`: page directory, up to 127 threads, 8MB stack
- System calls in `syscall.c`: argument passing, process control, file operations

### Memory (`src/threads/`)

- `palloc.c` - Physical page allocator (4KB pages)
- `malloc.c` - Kernel heap allocator
- Separate user/kernel memory pools

### Kernel Utilities (`src/lib/kernel/`)

- `list.c/h` - Intrusive doubly-linked lists (used everywhere)
- `hash.c/h` - Hash tables with chaining
- `bitmap.c/h` - Bit array operations

## Critical Patterns

### Intrusive Lists

```c
// Lists are intrusive - elements contain list_elem, not vice versa
list_push_back(&ready_list, &thread->elem);
struct thread *t = list_entry(elem, struct thread, elem);

// Iteration pattern
for (struct list_elem *e = list_begin(&my_list);
     e != list_end(&my_list);
     e = list_next(e)) {
    struct thread *t = list_entry(e, struct thread, elem);
}
```

### Interrupt Handling

```c
// Always save and restore interrupt level
enum intr_level old_level = intr_disable();
// ... modify scheduler state ...
intr_set_level(old_level);

// Never sleep with interrupts disabled
```

## Common Pitfalls

- **Stack overflow**: Keep `struct thread` under 1KB, avoid large local variables
- **Priority inversion**: Implement priority donation when using locks
- **Missing PATH**: Must add `src/utils` to PATH for pintos command
- **Wrong code base**: Error "no rules to make target 'tests/threads/priority-starve.o'" means wrong repository

## Course Experiments

1. **实验一**: Development tools (gcc, make, gdb, git)
2. **实验二**: Shell implementation (cd, pwd, I/O redirection, signals)
3. **实验三**: Pintos Threads - priority scheduling, MLFQS
4. **实验四**: Pintos User Programs - argument passing, syscalls
5. **实验五**: Pintos File Systems - buffer cache, directory ops
6. **实验六**: Pintos Virtual Memory - page faults, swapping

**Grading**: 50% online judge (dev.etao.net) + 40% design report + 10% oral defense

**Passing**: Complete 实验二 or 实验三
**Good (80-89)**: Complete 实验二 + 实验四
**Excellent (90+)**: Complete 2+ of {实验三, 实验四, 实验五, 实验六}

## Key Files

**Core kernel**: `threads/thread.c`, `threads/synch.c`, `threads/switch.S`, `threads/init.c`
**User programs**: `userprog/process.c`, `userprog/syscall.c`, `userprog/exception.c`
**File system**: `filesys/inode.c`, `filesys/file.c`, `filesys/directory.c`
**Devices**: `devices/timer.c`, `devices/ide.c`, `devices/block.c`

## Online Judge

- Submit to: **dev.etao.net**
- Documentation: **docs.etao.net**
- Git repository: **gitlab.etao.net**
- Test cases are dynamically generated
- Must pass online judge before submitting to 学习通
