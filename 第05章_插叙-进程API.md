# 第05章 插叙：进程 API

## 🗺️ 知识导图

```mermaid
mindmap
  root((第5章<br/>进程API))
    fork 创建
      复制出子进程
      父得子PID 子得0
      子从fork返回处继续
      非确定性 谁先跑不定
    wait 等待
      父挂起等子结束
      使输出顺序确定
    exec 替换
      用新程序覆写当前进程
      成功则永不返回
      不创建新进程
    分离设计的威力
      shell工作循环
      重定向 close后open占fd1
      管道 pipe系统调用
    其他API
      kill 发信号
      ps top
    Lampson定律 做对事
```

## 🧭 本章定位
「插叙（interlude）」章——偏实践。讲清 UNIX 创建/控制进程的三个核心系统调用 **`fork()` / `exec()` / `wait()`**，以及它们**分离设计**的精妙之处（shell、重定向、管道都靠它）。

## 🔗 承上启下
第 4 章把进程定义成一个抽象对象，并列出了 create/destroy/wait 这类接口的轮廓，但都还停留在概念层面。本章把这些轮廓落到真实的 UNIX 系统调用上——fork 复制、exec 替换、wait 等待，并揭示它们「分离设计」为何能撑起 shell 的重定向与管道。也就是说，第 4 章定义了「进程是什么」，本章则教你「怎么动手创建和控制它」。至于这些进程具体如何在硬件上被运行和切换，要留给第 6 章的机制来回答。

## ⚡ TL;DR
UNIX 用一对「奇怪」的系统调用创建进程：**`fork()`** 复制出一个几乎一样的子进程（父得子 PID，子得 0）；**`exec()`** 把当前进程的代码**整体替换**成另一个程序（成功则永不返回）；**`wait()`** 让父进程等子进程结束。`fork` 与 `exec` **分离**，给了 shell 在两者之间「做手脚」的机会，从而轻松实现**重定向**和**管道**。

## 🎯 关键问题（The Crux）
> **如何创建并控制进程？**
> OS 该提供怎样的进程创建与控制接口，才能既方便又实用？
>
> **答案**：`fork()`（创建）、`exec()`（执行新程序）、`wait()`（等待），三者组合简单而强大。

## 🧠 核心概念
- **`fork()`**：创建子进程。子进程是父进程的**近似副本**（有自己独立的地址空间、寄存器、PC）。**返回值不同**：父进程得到子进程 PID，子进程得到 0，出错得到 <0。
- **非确定性（non-determinism）**：fork 后父子谁先运行**不确定**，由 CPU 调度程序决定——这是并发问题的根源。
- **`wait()` / `waitpid()`**：父进程阻塞，直到子进程结束才返回。可让输出变确定（保证子先于父打印）。
- **`exec()`**：用一个新程序**覆写**当前进程的代码段、静态数据、堆、栈，**不创建新进程**。**成功调用永不返回**。
- **`fork`/`exec` 分离的价值**：shell 可在 fork 之后、exec 之前修改环境（如改文件描述符），实现重定向、管道。

## 📖 正文笔记

### 5.1 fork()

`p1.c`：最简单的 fork 示例。

```c
int main(int argc, char *argv[]) {
    printf("hello world (pid:%d)\n", (int) getpid());
    int rc = fork();
    if (rc < 0) {           // fork 失败
        fprintf(stderr, "fork failed\n");
        exit(1);
    } else if (rc == 0) {   // 子进程：rc == 0
        printf("hello, I am child (pid:%d)\n", (int) getpid());
    } else {                // 父进程：rc == 子进程PID
        printf("hello, I am parent of %d (pid:%d)\n", rc, (int) getpid());
    }
    return 0;
}
```

运行结果（一种可能）：

```
prompt> ./p1
hello world (pid:29146)
hello, I am parent of 29147 (pid:29146)
hello, I am child (pid:29147)
```

关键点：
- `hello world` **只打印一次**——fork 之前的代码只属于父进程。
- fork 之后**变成两个进程**，都从 `fork()` **返回处**继续执行（不是从 main 开头）。
- **返回值不同**是区分父子的唯一手段：父进程得到子进程的 PID（正数），子进程得到 0。
- 子进程拥有**自己独立的地址空间、寄存器、PC**，不是共享父进程内存。
- 父子谁先运行**不确定（non-determinism）**，由 CPU 调度器决定。以下也是合法输出：
  ```
  hello world (pid:29146)
  hello, I am child (pid:29147)
  hello, I am parent of 29147 (pid:29146)
  ```

### 5.2 wait()

`p2.c`：父进程调 `wait(NULL)` 等子进程结束。

```c
int main(int argc, char *argv[]) {
    printf("hello world (pid:%d)\n", (int) getpid());
    int rc = fork();
    if (rc < 0) { fprintf(stderr, "fork failed\n"); exit(1); }
    else if (rc == 0) {
        printf("hello, I am child (pid:%d)\n", (int) getpid());
    } else {
        int wc = wait(NULL);   // 父进程挂起直到子进程结束
        printf("hello, I am parent of %d (wc:%d) (pid:%d)\n",
               rc, wc, (int) getpid());
    }
    return 0;
}
```

输出变得**确定**了：

```
prompt> ./p2
hello world (pid:29266)
hello, I am child (pid:29267)
hello, I am parent of 29267 (wc:29267) (pid:29266)
```

原因：即使父进程先运行，它也会在 `wait()` 处阻塞，直到子进程完成后 `wait()` 才返回。`wait()` 的返回值是已结束子进程的 PID。

### 5.3 exec()

`p3.c`：子进程用 `execvp()` 运行 `wc` 程序统计 p3.c 本身的行数/单词/字节。

```c
int main(int argc, char *argv[]) {
    printf("hello world (pid:%d)\n", (int) getpid());
    int rc = fork();
    if (rc < 0) { fprintf(stderr, "fork failed\n"); exit(1); }
    else if (rc == 0) {   // 子进程
        printf("hello, I am child (pid:%d)\n", (int) getpid());
        char *myargs[3];
        myargs[0] = strdup("wc");     // 程序名
        myargs[1] = strdup("p3.c");   // 参数
        myargs[2] = NULL;             // 参数列表结束标记
        execvp(myargs[0], myargs);    // 执行 wc
        printf("this shouldn't print out");  // 成功exec后永不到达
    } else {              // 父进程
        int wc = wait(NULL);
        printf("hello, I am parent of %d (wc:%d) (pid:%d)\n",
               rc, wc, (int) getpid());
    }
    return 0;
}
```

输出：

```
prompt> ./p3
hello world (pid:29383)
hello, I am child (pid:29384)
      29     107    1030 p3.c
hello, I am parent of 29384 (wc:29384) (pid:29383)
```

`exec()` 的工作方式：从可执行文件加载新代码和静态数据，**覆写当前进程的内存映像**（代码段、静态数据、堆、栈全部重置），然后执行新程序。它**不创建新进程**，PID 不变；成功调用**永不返回**（`printf("this shouldn't print out")` 永远不会执行）。

exec 变体：`execl / execle / execlp / execv / execvp`（参数传递方式略有不同）。

### 5.4 为什么这样设计 API（fork/exec 分离的妙处）

shell 的工作循环：显示提示符 → 读用户命令 → `fork()` → **子进程可在此修改环境** → `exec()` 运行命令 → 父进程 `wait()` 等完成 → 再显示提示符。

**fork 与 exec 分离**给了 shell 在两者之间「做手脚」的机会：

**① 输出重定向** `wc p3.c > newfile.txt`

```c
// p4.c：子进程中，fork 之后、exec 之前
close(STDOUT_FILENO);                              // 关闭 fd=1（标准输出）
open("./p4.output", O_CREAT|O_WRONLY|O_TRUNC, S_IRWXU); // 打开文件，得到 fd=1（最小可用）
// 之后 execvp("wc", ...) —— wc 的所有输出透明地写入文件
```

UNIX 总是分配**最小可用文件描述符**。关闭 fd=1 后再 open，新文件自动占据 fd=1，`wc` 的 `printf` 输出就被**透明地重定向**到文件，而非屏幕。

**② 管道** `grep foo file | wc -l`

用 `pipe()` 系统调用：前一进程的标准输出连接到内核管道队列，后一进程的标准输入连到同一管道，实现命令串联。

> 💡 **Lampson 定律**：「做对事（Get it right）。抽象和简化都不能替代做对事。」fork/exec 组合既简单又极其强大——UNIX 设计者做对了。

### 5.5 其他 API

- **`kill()`**：向进程发**信号（signal）**（SIGINT、SIGTERM、SIGKILL 等）；信号子系统提供丰富的进程间事件通知机制，可在 shell 中用 `Ctrl+C` 等触发。
- 命令行工具：**`ps`**（查看运行中的进程）、**`top`**（实时查看 CPU/内存占用）。
- 更完整版的等待：**`waitpid()`**（可指定等待特定 PID）。

### 5.6 小结

UNIX 进程 API 三件套——fork/exec/wait——看似奇怪，实则简洁强大。分离的设计不是偶然，而是专门为 shell 的重定向与管道而生。了解这些接口是理解系统编程的基础。

## 💡 三调用速查表
| 调用 | 作用 | 返回值关键点 |
|---|---|---|
| `fork()` | 创建子进程（复制） | 父←子PID，子←0，错←<0 |
| `exec()` | 用新程序覆写当前进程 | **成功则不返回** |
| `wait()` | 父等子结束 | 返回结束子进程的 PID |

## ⚠️ 易混淆 / 易错点
- **fork 返回值**：父进程拿到的是**子进程 PID**（非 0），子进程拿到 **0**。记反就全乱。
- **fork 后子进程从哪开始**：从 **fork 调用返回处**继续，**不是**从 main 头开始。
- **exec 不创建新进程**：它是「原地换人」，PID 不变，旧程序被彻底替换；成功后**绝不返回**。
- **子进程 ≠ 完全拷贝**：地址空间、寄存器是独立副本，但 fork 返回值不同；这是区分父子的关键。
- **非确定性**：单 CPU 上父子先后由调度器定，不要假设固定顺序（除非用 wait）。
- **重定向原理依赖「最小可用 fd」**：必须先 close(1) 再 open，新 fd 才会落到 1 号位。

## 📑 术语表（中英）
| 中文 | 英文 |
|---|---|
| 系统调用 | system call |
| 子进程 / 父进程 | child / parent process |
| 进程标识符 | process identifier (PID) |
| 非确定性 | non-determinism |
| 重定向 | redirection |
| 管道 | pipe |
| 标准输出 | standard output |
| 信号 | signal |
| shell | shell |

## ✅ 复习自测
1. **`fork()` 的返回值在父、子进程中分别是什么？** → 父：子进程 PID；子：0；出错：<0。
2. **子进程从程序的哪个位置开始执行？** → 从 fork 返回处继续（不是 main 开头）。
3. **`exec()` 成功后会返回吗？** → 不会，它已把当前进程换成新程序。
4. **`exec()` 创建新进程吗？** → 不，原地覆写当前进程映像，PID 不变。
5. **`wait()` 有什么用？** → 父进程挂起直到子进程结束，可让输出顺序确定。
6. **fork/exec 为什么要分离？** → 给 shell 在两者之间修改环境的机会，实现重定向、管道等。
7. **`wc p3.c > newfile.txt` 重定向怎么实现？** → 子进程先 close 标准输出(fd1)，再 open 文件占据 fd1，exec 后输出自动写入文件。
8. **管道用哪个系统调用？** → `pipe()`。
9. **怎样向进程发送终止等信号？** → `kill()` 系统调用。

## 🔑 记忆锚点
**「fork 分身、exec 换脸、wait 守候」**：fork 复制出分身（父记 PID、子记 0），子分身用 exec 换成别的程序（换了就回不来），父进程 wait 守在门口等它回来。fork 与 exec 之间的缝隙，正是 shell 玩重定向和管道的舞台。
