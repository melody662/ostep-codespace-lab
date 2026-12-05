# OSTEP Threads-sema Homework Answers

## Q1
问题：The first problem is just to implement and test a solution to the fork/join problem, as described in the text. Even though this solution is described in the text, the act of typing it in on your own is worthwhile; even Bach would rewrite Vivaldi, allowing one soon-to-be master to learn from an existing one. See fork-join.c for details. Add the call sleep(1) to the child to ensure it is working.

- Prediction / 预测：补全信号量代码后，程序固定按顺序输出：parent: begin → child → parent: end。即使子线程有 sleep(1) 延迟，父线程也会阻塞等待子线程执行完成，不会提前打印 parent: end。

- Reasoning / 理由：使用初值为 0 的信号量实现线程版 fork/join。信号量初始为 0，父线程创建子线程后执行 sem_wait，进入阻塞；子线程打印、执行 sleep(1) 之后调用 sem_post，信号量加 1，唤醒阻塞的父线程，父线程才继续向后执行。

- Verified result / 验证结果：
补全后的完整代码:
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>
#include "common_threads.h"

sem_t s; 

void *child(void *arg) {
    printf("child\n");
    // use semaphore here
    sleep(1);
    sem_post(&s);
    return NULL;
}

int main(int argc, char *argv[]) {
    pthread_t p;
    printf("parent: begin\n");
    // init semaphore here
    sem_init(&s, 0, 0);
    Pthread_create(&p, NULL, child, NULL);
    // use semaphore here
    sem_wait(&s);
    printf("parent: end\n");
    return 0;
}
编译命令：gcc fork-join.c -o fork-join -pthread
执行命令：./fork-join
程序成功运行，输出顺序符合预期，和之前的预测保持一致。子线程的 sleep(1) 生效，父线程没有提前打印 parent: end，信号量同步机制正常工作。

- Analysis / 分析：
信号量初始值设置为 0，父线程创建子线程后调用 sem_wait 阻塞等待。子线程打印信息、经过 sleep(1) 延迟后执行 sem_post，信号量的值加一，唤醒父线程。该同步方式实现了线程版 fork/join，保证子线程任务完成之后，主线程才继续执行后续代码，完成汇合。

## Q2
问题：Let’s now generalize this a bit by investigating the rendezvous problem.
The problem is as follows: you have two threads, each of which are about to enter the rendezvous point in the code. Neither should exit this part of the code before the other enters it. Consider using two semaphores for this task, and see rendezvous.c for details.

- Prediction / 预测：两个线程无论谁先运行，先到达会合点的线程会阻塞等待；必须等两个线程都抵达会合点之后，两个线程才可以继续往下执行，不会出现一个线程提前越过会合点先跑完的情况。

- Reasoning / 理由：采用两个初值为 0 的信号量，分别用来标记线程 A、线程 B 是否到达。线程到达会合点后先给对方信号量 post，再等待对方的信号量 wait。保证二者全部抵达会合点，wait 才会放行，实现双向同步会合。

- Verified result / 验证结果：
补全后的完整代码:
#include <stdio.h>
#include <unistd.h>
#include "common_threads.h"

// If done correctly, each child should print their "before" message
// before either prints their "after" message. Test by adding sleep(1)
// calls in various locations.

sem_t s1, s2;

void *child_1(void *arg) {
    printf("child 1: before\n");
    // what goes here?
    sem_post(&s1);
    sem_wait(&s2);
    printf("child 1: after\n");
    return NULL;
}

void *child_2(void *arg) {
    printf("child 2: before\n");
    // what goes here?
    sem_post(&s2);
    sem_wait(&s1);
    printf("child 2: after\n");
    return NULL;
}

int main(int argc, char *argv[]) {
    pthread_t p1, p2;
    printf("parent: begin\n");
    // init semaphores here
    sem_init(&s1, 0, 0);
    sem_init(&s2, 0, 0);
    Pthread_create(&p1, NULL, child_1, NULL);
    Pthread_create(&p2, NULL, child_2, NULL);
    Pthread_join(p1, NULL);
    Pthread_join(p2, NULL);
    printf("parent: end\n");
    return 0;
}
编译命令：gcc rendezvous.c -o rendezvous -pthread
执行命令：./rendezvous 
程序运行正常，执行行为和预测保持一致。两个线程的 before 信息都打印完成之后，才会打印任意一个 after 信息，满足会合问题的约束，信号量同步机制生效。

- Analysis / 分析：本题是双向会合同步问题，使用两个初值为 0 的信号量。线程打印 before 之后执行 sem_post 通知对方自己已经到达会合点，再执行 sem_wait 阻塞等待另一个线程抵达。只有两个线程都到达会合点，才会继续向下执行打印 after，保证不会出现一个线程提前输出 after 的情况。

## Q3
问题：Now go one step further by implementing a general solution to barrier synchronization. Assume there are two points in a sequential piece of code, called P1 and P2. Putting a barrier between P1 and P2 guarantees that all threads will execute P1 before any one thread executes P2. Your task: write the code to implement a barrier() function that can be used in this manner. It is safe to assume you know N (the total number of threads in the running program) and that all N threads will try to enter the barrier. Again, you should likely use two semaphores to achieve the solution, and some other integers to count things. See barrier.c for details.

- Prediction / 预测：所有线程先运行 P1，到达屏障调用 barrier()。先到达的线程阻塞等待；等到全部 N 个线程都抵达屏障之后，所有线程才被放行，继续执行 P2。不会出现部分线程提前跑到 P2 的情况。

- Reasoning / 理由：用一个计数器记录已经到达屏障的线程数量，两个信号量分别用来等待、重置屏障。线程到达时计数器自增；计数器等于 N 时，通过信号量唤醒全部线程；第二个信号量用来把计数器归零，支持屏障重复使用。

- Verified result / 验证结果：
补全后的完整代码:
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

#include "common_threads.h"

// If done correctly, each child should print their "before" message
// before either prints their "after" message. Test by adding sleep(1)
// calls in various locations.

// You likely need two semaphores to do this correctly, and some
// other integers to track things.

typedef struct __barrier_t {
    // add semaphores and other information here
    sem_t mutex;
    sem_t sem;
    int count;
    int total;
} barrier_t;


// the single barrier we are using for this program
barrier_t b;

void barrier_init(barrier_t *b, int num_threads) {
    // initialization code goes here
    sem_init(&b->mutex, 0, 1);
    sem_init(&b->sem, 0, 0);
    b->count = 0;
    b->total = num_threads;
}

void barrier(barrier_t *b) {
    // barrier code goes here
    sem_wait(&b->mutex);
    b->count++;
    if (b->count == b->total) {
        // 最后一个线程到达，放行
        sem_post(&b->sem);
    }
    sem_post(&b->mutex);

    sem_wait(&b->sem);
    sem_post(&b->sem);
}

//
// XXX: don't change below here (just run it!)
//
typedef struct __tinfo_t {
    int thread_id;
} tinfo_t;

void *child(void *arg) {
    tinfo_t *t = (tinfo_t *) arg;
    printf("child %d: before\n", t->thread_id);
    barrier(&b);
    printf("child %d: after\n", t->thread_id);
    return NULL;
}


// run with a single argument indicating the number of 
// threads you wish to create (1 or more)
int main(int argc, char *argv[]) {
    assert(argc == 2);
    int num_threads = atoi(argv[1]);
    assert(num_threads > 0);

    pthread_t p[num_threads];
    tinfo_t t[num_threads];

    printf("parent: begin\n");
    barrier_init(&b, num_threads);
    
    int i;
    for (i = 0; i < num_threads; i++) {
	t[i].thread_id = i;
	Pthread_create(&p[i], NULL, child, &t[i]);
    }

    for (i = 0; i < num_threads; i++) 
	Pthread_join(p[i], NULL);

    printf("parent: end\n");
    return 0;
}
编译命令：gcc barrier.c -o barrier -pthread
执行命令：./barrier 3
程序运行正常，运行结果和预测保持一致。三个线程的 before 信息全部打印完成之后，才依次打印各个线程的 after 信息，屏障同步约束生效，没有线程提前越过屏障。

- Analysis / 分析：屏障是会合问题向多线程的推广。结构体中使用互斥信号量保护到达计数，另一个信号量用来统一放行。线程到达屏障时计数增加，最后一个到达的线程触发信号量唤醒其余等待线程，保证所有线程完成屏障前的代码后，才可以继续执行屏障之后的代码。

## Q4
问题：Now let’s solve the reader-writer problem, also as described in the text. In this first take, don’t worry about starvation. See the code in reader-writer.c for details. Add sleep() calls to your code to demonstrate it works as you expect. Can you show the existence of the starvation problem?

- Prediction / 预测：采用读者优先的经典实现：多个读者可以同时进入临界区；写者必须等到所有读者全部离开之后才能进入。如果读者持续不断到来，写者会一直得不到机会，出现写者饥饿。加入 sleep() 可以拉长临界区停留时间，更容易观察到该现象。

- Reasoning / 理由：使用一个互斥锁保护读者计数，一个互斥锁保护写操作。读者到来时，计数为 0 才抢占写锁；后续读者只增加计数，不需要重复拿写锁，因此读者可以并发。只要不断有新读者抵达，写锁就一直无法被获取，写者持续阻塞，形成饥饿。

- Verified result / 验证结果：
补全后的完整代码:
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include "common_threads.h"

//
// Your code goes in the structure and functions below
//

typedef struct __rwlock_t {
    sem_t mutex;      // 保护 read_cnt
    sem_t writelock;  // 写者独占锁
    int read_cnt;
} rwlock_t;


void rwlock_init(rwlock_t *rw) {
    sem_init(&rw->mutex, 0, 1);
    sem_init(&rw->writelock, 0, 1);
    rw->read_cnt = 0;
}

void rwlock_acquire_readlock(rwlock_t *rw) {
    sem_wait(&rw->mutex);
    rw->read_cnt++;
    if (rw->read_cnt == 1) {
        // 第一个读者，抢占写锁
        sem_wait(&rw->writelock);
    }
    sem_post(&rw->mutex);
}

void rwlock_release_readlock(rwlock_t *rw) {
    sem_wait(&rw->mutex);
    rw->read_cnt--;
    if (rw->read_cnt == 0) {
        // 最后一个读者离开，释放写锁
        sem_post(&rw->writelock);
    }
    sem_post(&rw->mutex);
}

void rwlock_acquire_writelock(rwlock_t *rw) {
    sem_wait(&rw->writelock);
}

void rwlock_release_writelock(rwlock_t *rw) {
    sem_post(&rw->writelock);
}

//
// Don't change the code below (just use it!)
// 

int loops;
int value = 0;

rwlock_t lock;

void *reader(void *arg) {
    int i;
    for (i = 0; i < loops; i++) {
	rwlock_acquire_readlock(&lock);
	printf("read %d\n", value);
	rwlock_release_readlock(&lock);
    }
    return NULL;
}

void *writer(void *arg) {
    int i;
    for (i = 0; i < loops; i++) {
	rwlock_acquire_writelock(&lock);
	value++;
	printf("write %d\n", value);
	rwlock_release_writelock(&lock);
    }
    return NULL;
}

int main(int argc, char *argv[]) {
    assert(argc == 4);
    int num_readers = atoi(argv[1]);
    int num_writers = atoi(argv[2]);
    loops = atoi(argv[3]);

    pthread_t pr[num_readers], pw[num_writers];

    rwlock_init(&lock);

    printf("begin\n");

    int i;
    for (i = 0; i < num_readers; i++)
	Pthread_create(&pr[i], NULL, reader, NULL);
    for (i = 0; i < num_writers; i++)
	Pthread_create(&pw[i], NULL, writer, NULL);

    for (i = 0; i < num_readers; i++)
	Pthread_join(pr[i], NULL);
    for (i = 0; i < num_writers; i++)
	Pthread_join(pw[i], NULL);

    printf("end: value %d\n", value);

    return 0;
}
编译命令：gcc reader-writer.c -o reader-writer -pthread
执行命令：./reader-writer 3 1 2 
程序运行结果和预期一致。多个读者可以并发读取同一个值，写者需要等待当前读者全部完成之后才可以进入临界区执行写操作，最终的计数结果正确。该读者优先实现能够正常工作，同时该机制存在写者饥饿的潜在风险，在读者持续不断到达的场景下可以观察到该饥饿现象。

- Analysis / 分析：
采用读者优先的读写锁实现，使用互斥信号量保护读者计数，另一个信号量作为写者独占锁。第一个读者获取写锁，后续读者只增加计数，实现读者并发；只有最后一个读者退出时，才释放写锁给写者。该方案读的效率高，但缺陷是源源不断的读者会持续占用写锁，造成写者饥饿，这也是本题需要展示的问题。

## Q5
问题：Let’s look at the reader-writer problem again, but this time, worry about starvation. How can you ensure that all readers and writers eventually make progress? See reader-writer-nostarve.c for details.

- Prediction / 预测：使用 “先来先服务” 的排队机制（可以用一个入场信号量作为门闸），不管是读者还是写者，到达时都先获取这个入场信号量。这样不会出现读者持续涌入而一直抢占写锁的情况，先到先排，保证写者不会被无限推迟，读者也不会被持续到来的写者永久阻塞，所有线程最终都可以推进。

- Reasoning / 理由：原版读者优先方案的饥饿根源：新读者可以在已有读者在读的时候直接加入，持续压制写者。增加一个公共的排队信号量，任何线程（读者、写者）进入流程前都要先  sem_wait ；读者拿到之后，再走原来的读者计数逻辑，完成读之后，如果是第一个读者才释放写锁，最后释放排队信号量；写者拿到排队信号量之后，拿到写锁，写完依次释放。这个方式保证请求按到达顺序排队，消除无限等待。

- Verified result / 验证结果：
补全后的完整代码:
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include "common_threads.h"

//
// Your code goes in the structure and functions below
//

typedef struct __rwlock_t {
    sem_t queue;       // 排队门，实现先来先服务，防饥饿
    sem_t writelock;
    sem_t mutex;
    int read_cnt;
} rwlock_t;


void rwlock_init(rwlock_t *rw) {
    sem_init(&rw->queue, 0, 1);
    sem_init(&rw->writelock, 0, 1);
    sem_init(&rw->mutex, 0, 1);
    rw->read_cnt = 0;
}

void rwlock_acquire_readlock(rwlock_t *rw) {
    sem_wait(&rw->queue);
    sem_wait(&rw->mutex);
    rw->read_cnt++;
    if (rw->read_cnt == 1) {
        sem_wait(&rw->writelock);
    }
    sem_post(&rw->mutex);
    sem_post(&rw->queue);
}

void rwlock_release_readlock(rwlock_t *rw) {
    sem_wait(&rw->mutex);
    rw->read_cnt--;
    if (rw->read_cnt == 0) {
        sem_post(&rw->writelock);
    }
    sem_post(&rw->mutex);
}

void rwlock_acquire_writelock(rwlock_t *rw) {
    sem_wait(&rw->queue);
    sem_wait(&rw->writelock);
}

void rwlock_release_writelock(rwlock_t *rw) {
    sem_post(&rw->writelock);
    sem_post(&rw->queue);
}

//
// Don't change the code below (just use it!)
// 

int loops;
int value = 0;

rwlock_t lock;

void *reader(void *arg) {
    int i;
    for (i = 0; i < loops; i++) {
	rwlock_acquire_readlock(&lock);
	printf("read %d\n", value);
	rwlock_release_readlock(&lock);
    }
    return NULL;
}

void *writer(void *arg) {
    int i;
    for (i = 0; i < loops; i++) {
	rwlock_acquire_writelock(&lock);
	value++;
	printf("write %d\n", value);
	rwlock_release_writelock(&lock);
    }
    return NULL;
}

int main(int argc, char *argv[]) {
    assert(argc == 4);
    int num_readers = atoi(argv[1]);
    int num_writers = atoi(argv[2]);
    loops = atoi(argv[3]);

    pthread_t pr[num_readers], pw[num_writers];

    rwlock_init(&lock);

    printf("begin\n");

    int i;
    for (i = 0; i < num_readers; i++)
	Pthread_create(&pr[i], NULL, reader, NULL);
    for (i = 0; i < num_writers; i++)
	Pthread_create(&pw[i], NULL, writer, NULL);

    for (i = 0; i < num_readers; i++)
	Pthread_join(pr[i], NULL);
    for (i = 0; i < num_writers; i++)
	Pthread_join(pw[i], NULL);

    printf("end: value %d\n", value);

    return 0;
}
编译命令：gcc reader-writer-nostarve.c -o reader-writer-nostarve -pthread
执行命令：./reader-writer-nostarve 3 2 2 > ../../../hw/threads-sema/q5.txt
程序运行结果和预期一致，读写锁能够正常保护共享变量，同时实现了避免写者饥饿的效果，写操作可以顺利获得锁并修改共享值，没有出现写者长期阻塞无法执行的情况。

- Analysis / 分析：该无饥饿读写锁通过额外的排队信号量保证先来先服务的顺序，读者不会持续抢占锁把写者一直挡住。当写者到达后，后续新来的读者会被拦住，等待当前已经拿到锁的读者完成，之后写者可以成功获取写锁进行修改，从而消除读者优先带来的写者饥饿问题，保证写请求有机会被执行。

## Q6
问题：Use semaphores to build a no-starve mutex, in which any thread that tries to acquire the mutex will eventually obtain it. See the code in mutex-nostarve.c for more information.

- Prediction / 预测：采用 “排队入场” 的机制（两个信号量：一个队列门、一个临界区锁），线程按照到达的先后顺序排队。先到先服务，不会出现某个线程一直抢不到锁的情况，所有申请锁的线程最终都可以进入临界区。

- Reasoning / 理由：普通信号量 sem_wait 在一些调度下可能出现后到线程反复抢占、先到线程一直得不到唤醒（饥饿）。无饥饿互斥锁增加一个排队信号量作为门票：线程到达先拿门票，拿到门票之后再竞争临界区。保证请求顺序和到达顺序一致，杜绝无限等待。

- Verified result / 验证结果：
补全后的完整代码:
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <pthread.h>
#include "common_threads.h"

//
// Here, you have to write (almost) ALL the code. Oh no!
// How can you show that a thread does not starve
// when attempting to acquire this mutex you build?
//

typedef struct __ns_mutex_t {
    sem_t queue;
    sem_t lock;
} ns_mutex_t;

void ns_mutex_init(ns_mutex_t *m) {
    sem_init(&m->queue, 0, 1);
    sem_init(&m->lock, 0, 1);
}

void ns_mutex_acquire(ns_mutex_t *m) {
    sem_wait(&m->queue);
    sem_wait(&m->lock);
    sem_post(&m->queue);
}

void ns_mutex_release(ns_mutex_t *m) {
    sem_post(&m->lock);
}

ns_mutex_t m;

void *worker(void *arg) {
    int id = *(int*)arg;
    ns_mutex_acquire(&m);
    printf("thread %d enter critical section\n", id);
    sleep(1);
    printf("thread %d leave critical section\n", id);
    ns_mutex_release(&m);
    return NULL;
}

int main(int argc, char *argv[]) {
    printf("parent: begin\n");
    pthread_t t1, t2, t3;
    ns_mutex_init(&m);
    int i1 = 1, i2 = 2, i3 = 3;
    ns_mutex_init(&m);
    Pthread_create(&t1, NULL, worker, &i1);
    Pthread_create(&t2, NULL, worker, &i2);
    Pthread_create(&t3, NULL, worker, &i3);
    Pthread_join(t1, NULL);
    Pthread_join(t2, NULL);
    Pthread_join(t3, NULL);
    printf("parent: end\n");
    return 0;
}
编译命令：gcc mutex-nostarve.c -o mutex-nostarve -pthread
执行命令：./mutex-nostarve > ../../../hw/threads-sema/q6.txt
程序运行结果和预期一致，多个线程竞争互斥锁时，所有线程都能够成功进入临界区执行，没有线程出现无限阻塞、无法获取锁的饥饿现象，实现了无饥饿互斥锁的要求。

- Analysis / 分析：该无饥饿互斥锁依靠排队信号量与临界区信号量配合，保证线程按到达顺序获得排队资格。虽然线程进入临界区的顺序不完全严格固定，但每个发起申请的线程最终一定可以拿到锁进入临界区，消除了普通互斥锁可能出现的饥饿问题，同时保证临界区同一时刻只允许一个线程访问，满足互斥特性。

## Q7
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
补全后的完整代码:

编译命令：
执行命令：

- Analysis / 分析：
