# 第27章 插叙：线程 API

## 🗺️ 知识导图

```mermaid
mindmap
  root((第27章<br/>线程API))
    线程创建
      pthread_create 四参数
        thread 线程句柄
        attr 属性 通常NULL
        start_routine 函数指针
        arg 传给函数的参数
      用void指针传任意类型
    线程完成
      pthread_join 等待并取返回值
      不需参数返回值就传NULL
      切勿返回栈上变量的指针
      长期服务程序可不join
    锁
      pthread_mutex_lock unlock
      必须正确初始化
        静态 PTHREAD_MUTEX_INITIALIZER
        动态 pthread_mutex_init
      检查返回值 用包装函数
      细粒度 不同锁护不同数据
      trylock timedlock
    条件变量
      pthread_cond_wait signal
      必须配一把锁
      wait会释放锁并睡眠 醒来重获锁
      务必用while而非if重查条件
      切勿用标志变量自旋同步
    编译
      include pthread.h 链接 -pthread
```

## 🔗 承上启下
第 26 章把并发的问题摆明了——多线程共享数据会产生竞态,我们需要互斥和同步。但在动手解决之前,得先认识工具:**线程到底怎么创建、怎么等待、怎么加锁、怎么发信号?** 本章就是一篇偏参考性的「API 插叙」,把 POSIX(pthread)库最核心的四组接口讲清楚:**创建(create)、等待(join)、锁(mutex)、条件变量(cond)**。它不解决「逻辑怎么对」的难题(那是第 28 章起的硬骨头),只先让你会用这些零件。一句话:第 26 章告诉你「为什么难」,本章告诉你「用什么工具」,第 28 章起才教你「怎么用对」。

## ⚡ TL;DR
POSIX 线程(pthread)的四组核心 API:**`pthread_create`**(创建,四参数:线程句柄/属性/函数指针/参数,用 `void*` 传任意类型)、**`pthread_join`**(等待线程结束并取返回值)、**`pthread_mutex_lock/unlock`**(加锁互斥)、**`pthread_cond_wait/signal`**(条件变量做睡眠/唤醒)。三条铁律:① **锁和条件变量必须正确初始化、检查返回值**;② **绝不返回指向栈上变量的指针**;③ **条件变量的 wait 要放在 `while` 循环里重查条件,且必须配一把锁,绝不用标志变量自旋同步**。编译要 `#include <pthread.h>` 并加 `-pthread`。**难的不是 API,而是并发逻辑**。

## 🎯 关键问题(The Crux)
> **如何创建和控制线程?**
> OS 该提供哪些创建/控制线程的接口?如何设计得易用实用?

## 🧠 核心概念
- **`pthread_create(thread, attr, start_routine, arg)`**:四参数——线程句柄、属性(通常 NULL)、要运行的**函数指针**、传给它的参数。用 `void*` 实现「传/返回任意类型」。
- **`pthread_join(thread, value_ptr)`**:等待指定线程结束,可取其返回值(不需要就传 NULL)。
- **`pthread_mutex_lock/unlock(mutex)`**:进入/离开临界区;持锁线程才能解锁。
- **锁的初始化**:静态 `PTHREAD_MUTEX_INITIALIZER` 或动态 `pthread_mutex_init`;用完 `pthread_mutex_destroy`。
- **细粒度锁(fine-grained)**:用不同的锁保护不同数据,提高并发(对比粗粒度的「一把大锁」)。
- **`trylock` / `timedlock`**:锁被占时立即失败 / 超时返回——用于避免无限期卡在获取锁中。
- **条件变量 `pthread_cond_wait(cond, mutex)` / `pthread_cond_signal(cond)`**:线程间信号;wait 会**释放锁并睡眠**,被唤醒后**重新获取锁**再返回。

## 📖 正文笔记

### 27.1 线程创建

**用结构体打包多个参数**（`arg` 参数只能是 `void*`，传多个值需要先打包）：
```c
typedef struct {
    int a;
    int b;
} myarg_t;

void *mythread(void *arg) {
    myarg_t *args = (myarg_t *) arg;
    printf("%d %d\n", args->a, args->b);
    return NULL;
}

int main() {
    pthread_t p;
    myarg_t args = { 10, 20 };
    pthread_create(&p, NULL, mythread, &args);
    pthread_join(p, NULL);
}
```

**传整数快捷写法**（只传一个整数时无需结构体，但要注意类型大小）：
```c
// 传入: (void *)(long)i   → 接收: (long)arg
```

- 创建线程像函数调用,但新线程**独立运行**,有自己的调用栈、共享同一地址空间。

### 27.2 线程完成

**用结构体返回多个结果**：
```c
typedef struct { int x; int y; } myret_t;

void *mythread(void *arg) {
    myret_t *rvals = (myret_t *) malloc(sizeof(myret_t)); // 放堆上!
    rvals->x = 1;
    rvals->y = 2;
    return (void *) rvals;
}

int main() {
    pthread_t p;
    myret_t *rvals;
    pthread_create(&p, NULL, mythread, NULL);
    pthread_join(p, (void **) &rvals);
    printf("returned %d %d\n", rvals->x, rvals->y);
    free(rvals);
}
```

⚠️ **绝不返回指向栈上分配变量的指针**（错误示例）：
```c
void *mythread(void *arg) {
    myret_t rvals;  // 栈上! 函数返回后释放!
    // ...
    return (void *) &rvals;  // 危险：返回悬挂指针
}
```
线程函数一返回,该栈帧就被销毁,`&rvals` 指向无效内存 → 未定义行为。返回值必须放**堆(malloc)**。

- 不是所有多线程代码都 join:长期服务程序(如 Web 服务器)可能不 join;并行计算程序通常 join。
- 「create 后立刻 join」其实等于普通过程调用——通常会创建多个线程才有意义。

### 27.3 锁
```c
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
pthread_mutex_lock(&lock);
x = x + 1;            // 临界区
pthread_mutex_unlock(&lock);
```
- lock 时若无人持锁则获得并进入;否则**阻塞直到锁可用**。
- **两个常见错误**:① **没正确初始化**(静态 INITIALIZER 或动态 init);② **没检查返回值**(失败会静默,可能多线程同进临界区)。建议用**包装函数**对返回码加 assert。
- **细粒度**:不同锁护不同数据,增并发。
- `trylock`(占用即失败)、`timedlock`(超时返回)——避免无限期卡住(如死锁场景)。

### 27.4 条件变量

**完整可运行示例**（子线程完成初始化后通知父线程继续）：
```c
int done  = 0;                          // 共享状态
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t  c = PTHREAD_COND_INITIALIZER;

void thr_exit() {                       // 子线程完成时调用
    Pthread_mutex_lock(&m);
    done = 1;
    Pthread_cond_signal(&c);            // 唤醒等待方
    Pthread_mutex_unlock(&m);
}

void thr_join() {                       // 父线程等待时调用
    Pthread_mutex_lock(&m);
    while (done == 0)                   // 必须 while!
        Pthread_cond_wait(&c, &m);      // 睡眠时释放 m,唤醒后重获 m
    Pthread_mutex_unlock(&m);
}
```

- **必须有 `done` 变量**:若去掉 `done`,直接 signal/wait — 子线程若先运行完 signal,父线程后才 wait 就会**永远睡眠**(信号丢失)!状态变量记录「已发生」。
- **必须配一把锁**:调用 wait/signal 时应持有该锁。
- **wait 为何带锁参数**:它会让调用者**睡眠时原子地释放锁**(否则别的线程拿不到锁来唤醒它),被唤醒返回前**重新获取锁**。
- **为何用 `while` 而非 `if`**:① 防止虚假唤醒(spurious wakeup);② 醒来时条件可能又变了。

⚠️ **绝不用标志变量自旋同步**——错误示例：
```c
// 等待方(错!)
while (ready == 0)  ; // 浪费CPU,极易出错

// 正确的等待方用 cond_wait(见上)
```
研究显示这种临时同步方案超过一半有并发 bug。

### 27.5 编译运行
- `#include <pthread.h>`,编译加 **`-pthread`**:`gcc -o main main.c -Wall -pthread`。

### 27.6 小结 + API 使用建议
- **保持简洁**、**减少线程交互**、**初始化锁/条件变量**、**检查返回值**、**注意传参与返回值(别传栈变量引用)**、**每线程有自己的栈(线程局部变量私有,共享数据放堆/全局)**、**总用条件变量发信号(别用标志)**、**多查手册**。
- **难的不是 API,是并发逻辑**。

## ⚠️ 易混淆 / 易错点
- **返回值/参数用 `void*`**:为了通用(传任意类型);需要时强制转换。
- **绝不返回栈变量指针**:返回值放堆。
- **锁必须初始化 + 检查返回值**:否则静默出错、多线程同进临界区。
- **cond_wait 必须配锁、必须 while 重查**:wait 睡眠时释放锁、唤醒后重获锁;while 防虚假唤醒和条件再变。
- **不要用标志变量自旋同步**:性能差且易错,用条件变量。
- **编译别忘 `-pthread`**。

## 📑 术语表(中英)
| 中文 | 英文 |
|---|---|
| 线程创建/等待 | pthread_create / pthread_join |
| 互斥量 | mutex |
| 函数指针 | function pointer |
| 细粒度/粗粒度锁 | fine-grained / coarse-grained lock |
| 条件变量 | condition variable |
| 虚假唤醒 | spurious wakeup |
| 线程局部存储 | thread-local storage |

## ✅ 复习自测
1. **`pthread_create` 的四个参数?** → 线程句柄、属性(通常NULL)、要运行的函数指针、传给它的参数。
2. **为什么参数和返回值用 `void*`?** → 为通用,可传/返回任意类型。
3. **`pthread_join` 做什么?** → 等待指定线程结束并取其返回值。
4. **为什么绝不能返回栈上变量的指针?** → 函数返回时栈变量被释放,指针悬空导致未定义行为;返回值应放堆。
5. **锁的两个常见错误?** → 没正确初始化、没检查返回值。
6. **细粒度锁的好处?** → 不同锁保护不同数据,提高并发。
7. **`pthread_cond_wait` 为什么要传锁?** → 它睡眠时释放锁(否则别人无法唤醒它),返回前重新获取锁。
8. **为什么条件判断要用 while 而不是 if?** → 防虚假唤醒,且醒来时条件可能又变了。
9. **为什么不能用标志变量自旋同步?** → 浪费 CPU 且极易出错。
10. **编译多线程程序需要加什么标志?** → `-pthread`。

## 🔑 记忆锚点
**「四件套:建、等、锁、唤」**:`create` 建线程(函数指针 + void* 传参)、`join` 等结束(别返回栈指针)、`mutex_lock/unlock` 上锁护临界区(记得初始化+查返回值)、`cond_wait/signal` 发信号(配锁 + while 重查 + 别用标志)。难的从来不是这套 API,而是并发逻辑。
