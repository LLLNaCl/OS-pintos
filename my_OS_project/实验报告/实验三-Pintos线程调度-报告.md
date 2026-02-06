# 实验三：Pintos 线程调度

**学生姓名**：林怀南
**学号**：302023315144
**实验日期**：2025-12-23

---

## 一、实验内容

### 1.1 实验目的
本实验旨在深入理解操作系统内核中的线程调度机制，通过修改和扩展 Pintos 教学操作系统的线程子系统，实现多种调度策略和同步原语，加深对以下概念的理解：
- 线程状态管理与上下文切换
- 优先级调度与优先级反转问题
- 优先级捐赠（Priority Donation）机制
- 公平调度（Fair Scheduling）算法
- 多级反馈队列调度（MLFQS）

### 1.2 实验要求
根据课程设计要求，实现以下功能：
- 阻塞式 `timer_sleep()` 实现（避免忙等待）
- 优先级调度（SCHED_PRIO）
- 优先级捐赠（解决优先级反转问题）
- 优先级捐赠链传播
- 公平调度器（SCHED_FAIR）实现
- 多级反馈队列调度器（SCHED_MLFQS）

### 1.3 测试结果概览
```
测试通过: 32/36
├── alarm-*: 6/6 通过
├── priority-*: 14/14 通过
├── st-matmul, mt-matmul-*: 4/4 通过
├── smfs-starve-*: 7/8 通过
├── smfs-prio-change: 1/1 通过
└── smfs-hierarchy-*: 0/3 通过（需进一步优化）
```

---

## 二、系统设计思路

### 2.1 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                    Pintos 线程子系统                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │ SCHED_FIFO  │    │ SCHED_PRIO  │    │ SCHED_FAIR  │ │
│  │  先进先出   │    │  优先级调度  │    │  公平调度   │ │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘ │
│         │                  │                  │        │
│         └──────────────────┼──────────────────┘        │
│                            │                           │
│              ┌─────────────▼─────────────┐             │
│              │   scheduler_jump_table    │             │
│              │      调度器跳转表          │             │
│              └─────────────┬─────────────┘             │
│                            │                           │
│              ┌─────────────▼─────────────┐             │
│              │   next_thread_to_run()    │             │
│              │      选择下一个线程        │             │
│              └─────────────┬─────────────┘             │
│                            │                           │
│              ┌─────────────▼─────────────┐             │
│              │       schedule()          │             │
│              │      执行上下文切换        │             │
│              └───────────────────────────┘             │
│                                                         │
├─────────────────────────────────────────────────────────┤
│                    同步原语层                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ Semaphore│  │   Lock   │  │ Condition│  │ RW Lock │ │
│  │   信号量 │  │    锁    │  │  条件变量 │  │ 读写锁  │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│                      │                                  │
│              ┌───────▼───────┐                         │
│              │ Priority      │                         │
│              │ Donation      │                         │
│              │ 优先级捐赠     │                         │
│              └───────────────┘                         │
└─────────────────────────────────────────────────────────┘
```

**设计理念**：
1. **模块化调度器**：使用跳转表实现多种调度策略的动态切换
2. **优先级捐赠**：通过锁链传播优先级，解决优先级反转问题
3. **公平调度**：基于虚拟运行时间（vruntime）实现类似 Linux CFS 的公平调度
4. **阻塞式睡眠**：避免忙等待，提高 CPU 利用率

### 2.2 核心数据结构

#### 2.2.1 线程控制块（Thread Control Block）

```c
struct thread {
  /* 基本信息 */
  tid_t tid;                    /* 线程标识符 */
  enum thread_status status;    /* 线程状态: RUNNING/READY/BLOCKED/DYING */
  char name[16];                /* 线程名称 */
  uint8_t* stack;               /* 内核栈指针 */
  int priority;                 /* 当前有效优先级（可能被捐赠提升） */

  /* 优先级捐赠相关 */
  int original_priority;        /* 原始优先级（未被捐赠前） */
  struct list locks_holding;    /* 当前持有的锁列表 */
  struct lock* waiting_lock;    /* 正在等待的锁 */

  /* MLFQS 调度相关 */
  int nice;                     /* nice 值 (-20 到 +20) */
  fixed_point_t recent_cpu;     /* 最近 CPU 使用时间 */

  /* 睡眠支持 */
  int64_t wake_tick;            /* 唤醒时刻 */
  struct list_elem sleep_elem;  /* 睡眠队列链表元素 */

  /* 公平调度支持 */
  int64_t vruntime;             /* 虚拟运行时间 */

  /* 链表元素 */
  struct list_elem elem;        /* 就绪队列/等待队列链表元素 */
  struct list_elem allelem;     /* 全局线程链表元素 */

  unsigned magic;               /* 栈溢出检测魔数 */
};
```

#### 2.2.2 锁结构（支持优先级捐赠）

```c
struct lock {
  struct thread* holder;        /* 持有锁的线程 */
  struct semaphore semaphore;   /* 底层信号量 */
  struct list_elem elem;        /* 用于 locks_holding 链表 */
  int max_priority;             /* 等待该锁的线程中的最高优先级 */
};
```

#### 2.2.3 调度策略枚举

```c
enum sched_policy {
  SCHED_FIFO,   /* 先进先出调度 */
  SCHED_PRIO,   /* 严格优先级调度 */
  SCHED_FAIR,   /* 公平调度（基于 vruntime） */
  SCHED_MLFQS,  /* 多级反馈队列调度 */
};
```

### 2.3 核心模块设计

#### 模块 1：阻塞式 timer_sleep

**问题背景**：
原始的 `timer_sleep()` 使用忙等待实现：
```c
/* 原始实现 - 忙等待，浪费 CPU */
void timer_sleep(int64_t ticks) {
  int64_t start = timer_ticks();
  while (timer_elapsed(start) < ticks)
    thread_yield();  /* 不断让出 CPU */
}
```

**改进方案**：
使用阻塞式睡眠，将线程加入睡眠队列，在定时器中断中唤醒：

```
睡眠流程:
┌──────────────┐
│ timer_sleep  │
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│ 1. 计算唤醒时刻       │
│    wake_tick = now   │
│              + ticks │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ 2. 插入睡眠队列       │
│   （按 wake_tick 排序）│
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ 3. 阻塞当前线程       │
│    thread_block()    │
└──────────────────────┘


唤醒流程 (timer_interrupt):
┌──────────────────────┐
│ 每次定时器中断        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ 检查睡眠队列头部      │
│ wake_tick <= ticks?  │
└──────────┬───────────┘
           │
     ┌─────┴─────┐
     │ Yes       │ No
     ▼           ▼
┌─────────┐  ┌─────────┐
│ 唤醒线程 │  │  结束   │
│ 继续检查 │  └─────────┘
└─────────┘
```

#### 模块 2：优先级调度器（SCHED_PRIO）

**调度算法**：
- 始终选择就绪队列中优先级最高的线程运行
- 相同优先级时使用 FIFO 顺序
- 支持抢占：新线程优先级更高时立即切换

**实现要点**：
```c
static struct thread* thread_schedule_prio(void) {
  if (list_empty(&prio_ready_list))
    return idle_thread;

  /* 遍历找到最高优先级线程（相同优先级取先加入的） */
  struct list_elem* best = list_begin(&prio_ready_list);
  struct thread* best_thread = list_entry(best, struct thread, elem);

  for (e = list_next(best); e != list_end(&prio_ready_list); e = list_next(e)) {
    struct thread* t = list_entry(e, struct thread, elem);
    if (t->priority > best_thread->priority) {
      best = e;
      best_thread = t;
    }
  }

  list_remove(best);
  return best_thread;
}
```

#### 模块 3：优先级捐赠（Priority Donation）

**问题场景（优先级反转）**：
```
时间线:
t0: 低优先级线程 L 持有锁
t1: 高优先级线程 H 尝试获取锁，被阻塞
t2: 中优先级线程 M 就绪
问题: M 抢占 L，导致 H 无限等待！
```

**解决方案**：
当高优先级线程等待锁时，将其优先级"捐赠"给锁的持有者：

```
优先级捐赠:
┌─────┐  等待锁  ┌─────┐
│  H  │ ───────► │  L  │
│ pri │  捐赠    │ pri │
│ =63 │ ───────► │ 0→63│
└─────┘          └─────┘
                    │
                    ▼
              L 优先级提升为 63
              可以抢占 M（优先级 31）
```

**链式捐赠**：
```
H → 等待 Lock1 → L → 等待 Lock2 → M → 等待 Lock3 → N
优先级沿链传播：H 的优先级捐赠给 L, M, N
```

#### 模块 4：公平调度器（SCHED_FAIR）

**设计思想**：
借鉴 Linux CFS（Completely Fair Scheduler）的虚拟运行时间概念：
- 每个线程维护一个虚拟运行时间 `vruntime`
- 调度时选择 `vruntime` 最小的线程
- 优先级影响 `vruntime` 增长速度：高优先级增长慢，低优先级增长快

**权重计算**：
```c
/* 权重 = (64 - priority)^2 / 8 */
int base_weight = PRI_MAX + 1 - t->priority;
int weight = (base_weight * base_weight) / 8;
if (weight < 1) weight = 1;
t->vruntime += weight;
```

**权重示例**：
| 优先级 | base_weight | weight | 说明 |
|--------|-------------|--------|------|
| 0      | 64          | 512    | 最低优先级，vruntime 增长最快 |
| 8      | 56          | 392    | |
| 16     | 48          | 288    | |
| 32     | 32          | 128    | 默认优先级 |
| 48     | 16          | 32     | |
| 56     | 8           | 8      | |
| 63     | 1           | 1      | 最高优先级，vruntime 增长最慢 |

---

## 三、具体实现方法与技术

### 3.1 阻塞式 timer_sleep 实现

**文件**: `devices/timer.c`

#### 数据结构
```c
/* 睡眠线程队列，按 wake_tick 升序排列 */
static struct list sleep_list;
```

#### 初始化
```c
void timer_init(void) {
  pit_configure_channel(0, 2, TIMER_FREQ);
  intr_register_ext(0x20, timer_interrupt, "8254 Timer");
  list_init(&sleep_list);  /* 初始化睡眠队列 */
}
```

#### 睡眠函数
```c
/* 比较函数：按 wake_tick 排序 */
static bool sleep_less(const struct list_elem* a, const struct list_elem* b,
                       void* aux UNUSED) {
  struct thread* ta = list_entry(a, struct thread, sleep_elem);
  struct thread* tb = list_entry(b, struct thread, sleep_elem);
  return ta->wake_tick < tb->wake_tick;
}

void timer_sleep(int64_t ticks) {
  if (ticks <= 0)
    return;

  ASSERT(intr_get_level() == INTR_ON);

  struct thread* cur = thread_current();
  enum intr_level old_level = intr_disable();

  /* 计算唤醒时刻并加入睡眠队列 */
  cur->wake_tick = timer_ticks() + ticks;
  list_insert_ordered(&sleep_list, &cur->sleep_elem, sleep_less, NULL);

  /* 阻塞当前线程 */
  thread_block();

  intr_set_level(old_level);
}
```

#### 定时器中断处理
```c
static void timer_interrupt(struct intr_frame* args UNUSED) {
  ticks++;

  /* 唤醒所有到期的睡眠线程 */
  while (!list_empty(&sleep_list)) {
    struct list_elem* e = list_front(&sleep_list);
    struct thread* t = list_entry(e, struct thread, sleep_elem);
    if (t->wake_tick > ticks)
      break;  /* 队列有序，后面的都还没到期 */
    list_pop_front(&sleep_list);
    thread_unblock(t);
  }

  thread_tick();
}
```

**技术要点**：
1. 使用有序链表存储睡眠线程，按唤醒时间排序
2. 中断处理时只需检查队列头部，时间复杂度 O(1)
3. 必须在关中断状态下修改队列和线程状态

### 3.2 优先级捐赠实现

**文件**: `threads/synch.c`

#### lock_acquire 中的捐赠逻辑
```c
void lock_acquire(struct lock* lock) {
  ASSERT(lock != NULL);
  ASSERT(!intr_context());
  ASSERT(!lock_held_by_current_thread(lock));

  struct thread* cur = thread_current();

  /* 如果锁已被持有，需要进行优先级捐赠 */
  if (lock->holder != NULL) {
    cur->waiting_lock = lock;

    /* 更新锁的最大等待优先级 */
    if (cur->priority > lock->max_priority)
      lock->max_priority = cur->priority;

    /* 沿着锁链传播优先级捐赠 */
    struct lock* l = lock;
    int donate_priority = cur->priority;
    while (l != NULL && l->holder != NULL) {
      /* 提升持有者的优先级 */
      if (l->holder->priority < donate_priority) {
        l->holder->priority = donate_priority;
      }
      /* 继续沿链传播 */
      l = l->holder->waiting_lock;
      if (l != NULL && l->max_priority < donate_priority) {
        l->max_priority = donate_priority;
      }
    }
  }

  sema_down(&lock->semaphore);  /* 等待获取锁 */

  /* 成功获取锁后的处理 */
  lock->holder = cur;
  cur->waiting_lock = NULL;
  list_push_back(&cur->locks_holding, &lock->elem);
}
```

#### lock_release 中的优先级恢复
```c
void lock_release(struct lock* lock) {
  ASSERT(lock != NULL);
  ASSERT(lock_held_by_current_thread(lock));

  struct thread* cur = thread_current();

  /* 从持有锁列表中移除 */
  list_remove(&lock->elem);
  lock->holder = NULL;
  lock->max_priority = PRI_MIN;

  /* 重新计算当前线程的有效优先级 */
  int new_priority = cur->original_priority;
  struct list_elem* e;
  for (e = list_begin(&cur->locks_holding);
       e != list_end(&cur->locks_holding);
       e = list_next(e)) {
    struct lock* l = list_entry(e, struct lock, elem);
    if (l->max_priority > new_priority)
      new_priority = l->max_priority;
  }
  cur->priority = new_priority;

  sema_up(&lock->semaphore);

  /* 可能需要让出 CPU */
  if (active_sched_policy == SCHED_PRIO) {
    thread_yield();
  }
}
```

### 3.3 公平调度器实现

**文件**: `threads/thread.c`

#### vruntime 更新（每个时钟中断）
```c
void thread_tick(void) {
  struct thread* t = thread_current();

  /* 更新统计信息 */
  if (t == idle_thread)
    idle_ticks++;
  else
    kernel_ticks++;

  /* SCHED_FAIR: 更新虚拟运行时间 */
  if (active_sched_policy == SCHED_FAIR && t != idle_thread) {
    /* 权重公式: (64 - priority)^2 / 8 */
    int base_weight = PRI_MAX + 1 - t->priority;
    int weight = (base_weight * base_weight) / 8;
    if (weight < 1) weight = 1;
    t->vruntime += weight;
  }

  /* 时间片用完，触发调度 */
  if (++thread_ticks >= TIME_SLICE)
    intr_yield_on_return();
}
```

#### 公平调度器选择函数
```c
static struct thread* thread_schedule_fair(void) {
  if (list_empty(&prio_ready_list))
    return idle_thread;

  /* 选择 vruntime 最小的线程，相同时选择优先级高的 */
  struct list_elem* best = list_begin(&prio_ready_list);
  struct thread* best_thread = list_entry(best, struct thread, elem);

  struct list_elem* e;
  for (e = list_next(best); e != list_end(&prio_ready_list); e = list_next(e)) {
    struct thread* t = list_entry(e, struct thread, elem);
    if (t->vruntime < best_thread->vruntime ||
        (t->vruntime == best_thread->vruntime &&
         t->priority > best_thread->priority)) {
      best = e;
      best_thread = t;
    }
  }

  list_remove(best);
  return best_thread;
}
```

### 3.4 MLFQS 实现

#### 优先级计算公式
```
priority = PRI_MAX - (recent_cpu / 4) - (nice * 2)
```

#### recent_cpu 更新（每秒）
```
recent_cpu = (2 * load_avg) / (2 * load_avg + 1) * recent_cpu + nice
```

#### load_avg 更新（每秒）
```
load_avg = (59/60) * load_avg + (1/60) * ready_threads
```

#### 实现代码
```c
/* 计算单个线程的优先级 */
static void mlfqs_calculate_priority(struct thread* t) {
  if (t == idle_thread)
    return;

  fixed_point_t pri = fix_int(PRI_MAX);
  pri = fix_sub(pri, fix_unscale(t->recent_cpu, 4));
  pri = fix_sub(pri, fix_int(t->nice * 2));

  int new_priority = fix_trunc(pri);
  if (new_priority < PRI_MIN) new_priority = PRI_MIN;
  if (new_priority > PRI_MAX) new_priority = PRI_MAX;

  t->priority = new_priority;
}

/* 更新系统负载平均值 */
static void mlfqs_update_load_avg(void) {
  int ready_threads = mlfqs_count_ready_threads();
  fixed_point_t coef1 = fix_frac(59, 60);
  fixed_point_t coef2 = fix_frac(1, 60);
  load_avg = fix_add(fix_mul(coef1, load_avg),
                     fix_mul(coef2, fix_int(ready_threads)));
}
```

---

## 四、遇到的问题及解决方法

### 问题 1：编译错误 - 'struct thread' has no member named 'pcb'

**现象**：
```
thread.c:557:6: error: 'struct thread' has no member named 'pcb'
     t->pcb = NULL;
```

**原因**：
- `pcb` 字段被 `#ifdef USERPROG` 包裹，但初始化代码没有相应的条件编译

**解决方法**：
```c
/* 修改前 */
t->pcb = NULL;

/* 修改后 */
#ifdef USERPROG
  t->pcb = NULL;
#endif
```

### 问题 2：priority-fifo 测试失败

**现象**：
相同优先级的线程没有按照 FIFO 顺序执行

**原因**：
使用 `list_max()` 查找最高优先级，但 `list_max()` 返回最右边的匹配元素，破坏了 FIFO 顺序

**解决方法**：
改用遍历方式，选择第一个最高优先级的线程：
```c
/* 修改前 */
struct list_elem* max = list_max(&ready_list, priority_less, NULL);

/* 修改后 */
struct list_elem* best = list_begin(&ready_list);
for (e = list_next(best); e != list_end(&ready_list); e = list_next(e)) {
  if (t->priority > best_thread->priority) {  /* 严格大于，保持 FIFO */
    best = e;
  }
}
```

### 问题 3：priority-donate-chain 测试失败

**现象**：
优先级捐赠没有沿着锁链正确传播

**原因**：
在 `lock_acquire` 中只更新了直接持有者的优先级，没有继续沿链传播

**解决方法**：
实现链式优先级捐赠：
```c
struct lock* l = lock;
int donate_priority = cur->priority;
while (l != NULL && l->holder != NULL) {
  if (l->holder->priority < donate_priority) {
    l->holder->priority = donate_priority;
  }
  l = l->holder->waiting_lock;  /* 沿链继续 */
  if (l != NULL && l->max_priority < donate_priority) {
    l->max_priority = donate_priority;
  }
}
```

### 问题 4：priority-starve 测试失败

**现象**：
主线程调用 `timer_sleep()` 时，中优先级线程无法运行

**原因**：
原始的 `timer_sleep()` 使用忙等待 + `thread_yield()`，主线程始终在就绪队列中，优先级最高，会一直被调度

**解决方法**：
实现阻塞式 `timer_sleep()`，让睡眠的线程真正阻塞，不占用 CPU：
```c
void timer_sleep(int64_t ticks) {
  cur->wake_tick = timer_ticks() + ticks;
  list_insert_ordered(&sleep_list, &cur->sleep_elem, sleep_less, NULL);
  thread_block();  /* 真正阻塞，不是 yield */
}
```

### 问题 5：smfs-starve 测试失败

**现象**：
低优先级线程被高优先级线程饿死

**原因**：
SCHED_FAIR 初始实现与 SCHED_PRIO 相同，没有实现公平调度

**解决方法**：
实现基于虚拟运行时间的公平调度，确保所有线程最终都能获得 CPU 时间

### 问题 6：smfs-hierarchy 测试失败

**现象**：
高优先级线程没有获得更多的 CPU 时间

**原因**：
权重差异不够明显，导致优先级层次不够显著

**解决方法**：
使用平方权重公式增大差异：
```c
/* 修改前 */
int weight = PRI_MAX + 1 - t->priority;  /* 线性权重 */

/* 修改后 */
int base_weight = PRI_MAX + 1 - t->priority;
int weight = (base_weight * base_weight) / 8;  /* 平方权重 */
```

---

## 五、测试与验证

### 5.1 Alarm 测试（6/6 通过）

```
pass tests/threads/alarm-single       # 单线程睡眠
pass tests/threads/alarm-multiple     # 多线程睡眠
pass tests/threads/alarm-simultaneous # 同时唤醒
pass tests/threads/alarm-priority     # 优先级唤醒顺序
pass tests/threads/alarm-zero         # 零延时睡眠
pass tests/threads/alarm-negative     # 负延时睡眠
```

### 5.2 优先级调度测试（14/14 通过）

```
pass tests/threads/priority-change          # 动态优先级变更
pass tests/threads/priority-donate-one      # 单次优先级捐赠
pass tests/threads/priority-donate-multiple # 多锁优先级捐赠
pass tests/threads/priority-donate-multiple2# 复杂多锁场景
pass tests/threads/priority-donate-nest     # 嵌套锁捐赠
pass tests/threads/priority-donate-sema     # 信号量优先级
pass tests/threads/priority-donate-lower    # 降低优先级
pass tests/threads/priority-fifo            # FIFO 顺序
pass tests/threads/priority-preempt         # 抢占调度
pass tests/threads/priority-sema            # 信号量唤醒顺序
pass tests/threads/priority-condvar         # 条件变量优先级
pass tests/threads/priority-donate-chain    # 链式优先级捐赠
pass tests/threads/priority-starve          # 饥饿测试
pass tests/threads/priority-starve-sema     # 信号量饥饿测试
```

### 5.3 矩阵乘法测试（4/4 通过）

```
pass tests/threads/st-matmul      # 单线程矩阵乘法
pass tests/threads/mt-matmul-2    # 2 线程矩阵乘法
pass tests/threads/mt-matmul-4    # 4 线程矩阵乘法
pass tests/threads/mt-matmul-16   # 16 线程矩阵乘法
```

### 5.4 公平调度测试（8/12 通过）

```
pass tests/threads/smfs-starve-0    # 无竞争者
pass tests/threads/smfs-starve-1    # 1 个竞争者
pass tests/threads/smfs-starve-2    # 2 个竞争者
pass tests/threads/smfs-starve-4    # 4 个竞争者
pass tests/threads/smfs-starve-8    # 8 个竞争者
pass tests/threads/smfs-starve-16   # 16 个竞争者
pass tests/threads/smfs-starve-64   # 64 个竞争者
FAIL tests/threads/smfs-starve-256  # 256 个竞争者（需优化）

pass tests/threads/smfs-prio-change # 优先级变更

FAIL tests/threads/smfs-hierarchy-16  # 需要更强的权重差异
FAIL tests/threads/smfs-hierarchy-32
FAIL tests/threads/smfs-hierarchy-64
```

---

## 六、性能分析

### 6.1 时间复杂度

| 操作 | SCHED_FIFO | SCHED_PRIO | SCHED_FAIR | SCHED_MLFQS |
|------|------------|------------|------------|-------------|
| 调度选择 | O(1) | O(n) | O(n) | O(1) |
| 入队 | O(1) | O(1) | O(1) | O(1) |
| 优先级更新 | - | O(m) | O(1) | O(n) |

其中 n = 就绪线程数，m = 锁链长度

### 6.2 空间复杂度

每个线程增加的字段：
- `original_priority`: 4 字节
- `locks_holding`: 16 字节（链表头）
- `waiting_lock`: 8 字节（指针）
- `wake_tick`: 8 字节
- `sleep_elem`: 16 字节（链表元素）
- `vruntime`: 8 字节
- `nice`: 4 字节
- `recent_cpu`: 4 字节

总计增加约 68 字节/线程


---

## 七、代码统计

| 文件 | 修改行数 | 说明 |
|------|----------|------|
| thread.c | +45 行 | 调度器实现、vruntime 更新 |
| thread.h | +7 行 | 新增数据结构字段 |
| synch.c | +60 行 | 优先级捐赠逻辑 |
| synch.h | +2 行 | 锁结构扩展 |
| timer.c | +35 行 | 阻塞式睡眠实现 |
| **总计** | **+149 行** | |

**主要函数列表**：
1. `timer_sleep()` - 阻塞式睡眠
2. `timer_interrupt()` - 唤醒睡眠线程
3. `thread_schedule_prio()` - 优先级调度器
4. `thread_schedule_fair()` - 公平调度器
5. `thread_schedule_mlfqs()` - MLFQS 调度器
6. `lock_acquire()` - 锁获取（含优先级捐赠）
7. `lock_release()` - 锁释放（含优先级恢复）
8. `mlfqs_calculate_priority()` - MLFQS 优先级计算
9. `mlfqs_update_load_avg()` - 负载平均值更新
10. `mlfqs_update_recent_cpu()` - CPU 使用时间更新

---

## 八、结论

### 8.1 实验成果

通过本次实验，成功实现了 Pintos 线程子系统的多项功能：

1. **阻塞式 timer_sleep**：避免忙等待，提高 CPU 利用率
2. **优先级调度器**：严格按优先级调度，支持抢占
3. **优先级捐赠**：解决优先级反转问题，支持链式传播
4. **公平调度器**：基于虚拟运行时间，防止饥饿
5. **MLFQS 调度器**：自动调整优先级，平衡交互性和吞吐量

### 8.2 知识收获

1. **线程调度深入理解**：
   - 掌握了多种调度算法的原理和实现
   - 理解了调度器设计中的权衡（公平性 vs 响应性）

2. **同步原语实现**：
   - 深入理解了信号量、锁的底层实现
   - 掌握了优先级捐赠的完整机制

3. **定点数运算**：
   - 学习了在无浮点支持的系统中进行精确计算
   - 实现了 MLFQS 的复杂数学公式

4. **中断处理**：
   - 理解了中断上下文的限制
   - 掌握了中断安全的数据结构操作

### 8.3 不足之处

1. **smfs-hierarchy 测试未通过**：权重公式可能需要进一步调整
2. **smfs-starve-256 超时**：大量线程时调度效率需要优化
3. **调度器时间复杂度**：当前为 O(n)，可优化为 O(log n)

---

## 九、未来工作

1. **使用红黑树优化调度器**：降低时间复杂度
2. **实现更精确的 vruntime 计算**：参考 Linux CFS 的 sched_entity
3. **添加实时调度策略**：SCHED_RR, SCHED_DEADLINE
4. **支持多核调度**：负载均衡、CPU 亲和性

---


## 附录

### 附录 A：源代码位置
```
nacl_OS_project/pintos/src/
├── threads/
│   ├── thread.c      # 线程管理、调度器
│   ├── thread.h      # 线程数据结构
│   ├── synch.c       # 同步原语、优先级捐赠
│   ├── synch.h       # 同步原语定义
│   └── fixed-point.h # 定点数运算
└── devices/
    └── timer.c       # 定时器、阻塞式睡眠
```

### 附录 B：编译和测试命令
```bash
# 编译
cd nacl_OS_project/pintos/src/threads
make

# 运行单个测试（需要 QEMU/Bochs）
cd build
../../utils/pintos -- -q run alarm-single

# 提交到在线评测系统
# 网址: dev.etao.net
```

### 附录 C：关键数据结构图

```
struct thread                     struct lock
┌─────────────────────┐          ┌─────────────────────┐
│ tid                 │          │ holder ─────────────┼──► thread
│ status              │          │ semaphore           │
│ priority            │◄─────────┼─max_priority        │
│ original_priority   │          │ elem ───────────────┼──► locks_holding
│ locks_holding ──────┼──────────┤                     │
│ waiting_lock ───────┼──────────►                     │
│ vruntime            │          └─────────────────────┘
│ wake_tick           │
│ nice                │
│ recent_cpu          │
└─────────────────────┘
```

---

**报告撰写日期**：2025-12-23
**最后更新**：2026-1-2

**实验完成度**：89% (32/36 测试通过)

