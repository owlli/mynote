# select/poll/epoll的区别和epoll原理



## 文件阻塞读

对于一个打开的socket文件来说，内核中两个队列，一个队列是进程等待队列，这里面存储阻塞读写这个文件的进程信息，另一个队列是数据队列，里面存储读写的数据。

对于一个以阻塞模式打开的socket来说，使用recv、accept函数无法读取到数据时，当前进程会阻塞住，此进程处于睡眠状态。描述当前进程的一种结构会加入到此文件的进程等待队列，这种结构中包含一个函数，调用这个函数会唤醒当前阻塞进程。

当此socket收到数据后，数据会放入数据接收队列，放入后，会触发一个回调，依次调用等待队列中进程结构的回调，唤醒各个睡眠进程继续读数据。

### 惊群问题

如果多个进程，同时读一个socket，当这个socket接收队列收到数据后，会把所有睡眠的进程都唤醒，这就是惊群。

曾经Linux系统有个经典的accept惊群问题困扰了大家非常久的时间，这个问题现在已经在内核得到解决，具体来讲就是当有新的连接进入到accept队列的时候，内核唤醒且仅唤醒一个进程来处理，这是通过以下的代码来实现的：

    list_for_each_entry_safe(curr, next, &q->task_list, task_list) {
        unsigned flags = curr->flags;
    
        if (curr->func(curr, mode, wake_flags, key) &&
                (flags & WQ_FLAG_EXCLUSIVE) && !--nr_exclusive)
            break;
    }
添加了一个WQ_FLAG_EXCLUSIVE标记，告诉内核进行排他性的唤醒，即唤醒一个进程后即退出唤醒的过程，问题得以解决。


## io多路复用介绍

### 含义

多路：多个文件io描述符

复用：使用一个线程（调用select、poll、epoll_wait函数的线程）来等待多个文件描述符的就绪状态

### 原理

都是把一个回调函数挂在文件描述符的等待队列上，当文件监控事件发生时（比如数据到来），会调用这个回调函数，从而唤醒阻塞在select/poll/epoll_wait函数的进程。

### 可用的文件类型

管道、终端、套接字、部分字符设备（看驱动有没有实现poll操作）。

磁盘文件不可使用，对于磁盘文件来说，不可使用io多路复用，因为磁盘文件是永远就绪的。比如read一个文件，read会立即返回，就算是空文件，read也能立即返回。



## select和poll的缺陷

### select

1. 性能差；
   1. select函数返回值是就绪的文件描述符个数，进程不知道哪个文件描述符准备好了，需要把监控的所有文件描述符遍历一遍；
   2. 每次调用都会把文件描述符列表拷贝到内核态，返回时又会把文件描述符列表从内核态拷贝到用户态；
   3. 每次select调用都会重新遍历所有fd、重新 `add_wait_queue` 注册回调，每次返回都要把挂在各文件上的回调摘掉，下次再挂。
2. 监控的文件描述符的数值大小有限制。select监控的文件描述符存在fd_set类型变量中，这是一个位图bitmap，有最大限制，一般占1024位，所以select最大的监控文件描述符是1023。

### poll

poll在内核实现中使用链表存储文件描述符，解决了监控文件描述符个数的限制，但是性能差问题没有解决。



## epoll原理

原理图：

![img](images/epoll原理图.png)



总的来说，就是创建一个int类型的epoll句柄后，这个epoll句柄下主要有三个成员：

1. 红黑树，这里会保存所有通过epoll_ctl添加进来的监控文件的文件句柄的封装结构epitem；
2. 阻塞线程队列，这里的队列保存阻塞在epoll_wait函数上的线程信息；
3. 就绪文件链表，这个链表保存存在就绪事件的文件句柄。

当使用epoll_ctl添加监控文件时，会在此文件的等待队列上挂一个entry结构，这个entry里有一个回调，当此文件的数据队列发生变化时（文件可写或可读了），会调用这个回调，这个回调里会判断是不是期望的监控的事件，如果是的话，就唤醒阻塞在epll_wait上的线程。

### 实现

下面代码来自centos7.6的3.10内核。

#### 创建epoll句柄，初始化相关数据结构

即`epoll_create`函数。

创建epoll句柄，初始化相关数据结构，epoll句柄的相关结构精简后如下：

```c
 struct eventpoll {
    // 阻塞在epoll_wait的task的睡眠队列
    wait_queue_head_t wq;
    // 存在就绪文件句柄的list，该list上的文件句柄事件将会全部上报给应用
    struct list_head rdllist;
    // 存放加入到此epoll句柄的文件句柄的红黑树容器
    struct rb_root rbr;
    // 该epoll结构对应的文件句柄，应用通过它来操作该epoll结构
    struct file *file;
};
```

调用流程如下：

```c
sys_epoll_create1
  └─ ep_alloc(&ep)
       ├─ 分配 struct eventpoll
       ├─ init_waitqueue_head(&ep->wq)      // epoll_wait 的睡眠队列
       ├─ INIT_LIST_HEAD(&ep->rdllist)      // “就绪链表”
       ├─ ep->rbr = RB_ROOT                 // 红黑树(存所有被监听fd)
       └─ anon_inode_getfile() → ep->file   // 生成 epoll 句柄 fd
```

#### 为epoll句柄添加文件句柄，注册睡眠entry的回调

即`epoll_ctl`函数，第二个参数为`EPOLL_CTL_ADD`。

这个函数主要做了两件事：

1. 为epoll句柄添加文件句柄；
2. 注册睡眠entry的回调。

整体的调用逻辑如下：

```c
sys_epoll_ctl(epfd, EPOLL_CTL_ADD, fd, event)
  └─ ep_insert(ep, event, tfile, fd)
       ├─ 分配 epitem(epi)，epi->ep = ep，epi->ffd = {tfile, fd}
       │
       ├─ init_poll_funcptr(&epq.pt, ep_ptable_queue_proc)   // ★设置 poll_table 的回调
       │
       ├─ revents = ep_item_poll(epi, &epq.pt)               // ★调用目标fd的poll
       │     └─ tfile->f_op->poll(tfile, pt)                 //   例如 tcp_poll / sock_poll
       │           └─ sock_poll_wait(file, sk_sleep(sk), pt)
       │                 └─ pt->_qproc(file, whead, pt)      //   回调到下面这个函数
       │                       └─ ep_ptable_queue_proc(file, whead, pt)
       │                            ├─ 分配 eppoll_entry(pwq)
       │                            ├─ init_waitqueue_func_entry(&pwq->wait, ep_poll_callback) // ★★埋下事件回调
       │                            └─ add_wait_queue(whead, &pwq->wait)   // 挂到 socket 的睡眠队列
       │
       ├─ ep_rbtree_insert(ep, epi)                          // 把 epi 插入红黑树 rbr
       │
       └─ if (revents & event->events) {                     // poll时发现已有事件
              list_add_tail(&epi->rdllink, &ep->rdllist)     // 直接进就绪链表
              wake_up_locked(&ep->wq)                        // 唤醒 epoll_wait
          }
```

##### 添加句柄

ep_insert函数中，将一个文件句柄，比如socket添加到epoll的rbr红黑树容器中，注意，这里的文件句柄最终也是一个包装结构，和epoll的结构体类似：

```c
struct epitem {
    // 该字段链接入epoll句柄的红黑树容器
    struct rb_node rbn;
    // 当该文件句柄有事件发生时，该字段链接入“就绪链表”，准备上报给用户态
    struct list_head rdllink;
    // 该字段封装实际的文件，我已经将其展开
    struct epoll_filefd {
        struct file *file;
        int fd;
    } ffd;
    // 反向指向其所属的epoll句柄
    struct eventpoll *ep;
};
```

##### 注册回调

* **进程的等待队列**

socket有一个等待队列，上面会挂等待的线程entry，使用ep_ctl添加监控文件时，会在这个队列上挂一个epoll_entry，当socket收到数据，会依次调用挂在队列上的回调函数，如果entry是阻塞在recv、accept上的线程，entry的回调函数default_wake_function会直接唤醒相关睡眠线程，如果entry是epoll_entry，回调函数ep_poll_callback会把当前文件的epi加入到epoll的rdllist链表，并检测是否有epoll_wait线程阻塞在这个epoll文件句柄上，有的话唤醒相关线程。

socket的等待队列结构如下：

```c
struct sock {
	// ...
	struct socket_wq __rcu	*sk_wq; //线程等待队列
	// ...
};
// 等待队列的相关结构，线程entry都会挂在task_list链表上
struct socket_wq {
	/* Note: wait MUST be first field of socket_wq */
	wait_queue_head_t	wait;
	struct fasync_struct	*fasync_list;
	struct rcu_head		rcu;
} ____cacheline_aligned_in_smp;
typedef struct __wait_queue_head wait_queue_head_t;
struct __wait_queue_head {
	spinlock_t lock;
	struct list_head task_list;
};
```

epoll_entry定义：

```c
/* Wait structure used by the poll hooks */
struct eppoll_entry {
	/* List header used to link this structure to the "struct epitem" */
	struct list_head llink;
	/* The "base" pointer is set to the container "struct epitem" */
	struct epitem *base;
	/*
	 * Wait queue item that will be linked to the target file wait
	 * queue head.
	 */
	wait_queue_t wait;
	/* The wait queue head that linked the "wait" wait queue item */
	wait_queue_head_t *whead;
};
// 挂在socket_wq的链表的结构定义
typedef struct __wait_queue wait_queue_t;
struct __wait_queue {
	unsigned int flags;
    // 至于这个private到底是什么，内核并不限制，显然，它可以是task，也可以是别的。
	void *private;
    // func会在ep_ptable_queue_proc函数里初始化为把当前epi添加到epoll的rdllist链表的回调函数ep_poll_callback
	wait_queue_func_t func;
	struct list_head task_list;
};
```

* **挂文件的等待队列**

在ep_insert时，会通过init_poll_funcptr(&epq.pt, ep_ptable_queue_proc);设置一个回调函数：ep_ptable_queue_proc，这个回调会把代表epi的eppoll_entry挂到socket的等待队列中，之后ep_insert里在执行ep_item_poll的tcp_poll时，因为回调不为空，所以会调用这个函数。

tcp socket的poll操作中，tcp_poll中会通过下面函数获取到自己的睡眠等待队列：

```c
static inline wait_queue_head_t *sk_sleep(struct sock *sk)
{
    return &rcu_dereference_raw(sk->sk_wq)->wait;
}
```

tcp_poll会调用sock_poll_wait，最终会调用到epoll_insert设置的回调函数ep_ptable_queue_proc，ep_ptable_queue_proc实现如下：

```c
// 此处的whead就是上面例子中的sk_sleep返回的wait_queue_head_t实例。
static void ep_ptable_queue_proc(struct file *file, wait_queue_head_t *whead,
                 poll_table *pt)
{
    struct epitem *epi = ep_item_from_epqueue(pt);
    struct eppoll_entry *pwq;

    if (pwq = kmem_cache_alloc(pwq_cache, GFP_KERNEL)) {
        // 发生事件即调用ep_poll_callback回调函数，该回调函数会将自己这个epitem加入到epoll的“就绪链表”中去。
        init_waitqueue_func_entry(&pwq->wait, ep_poll_callback);
        // 是否排他唤醒取决于用户的配置，有些IO是希望唤醒所有entry来处理，有些则不必。注意，这里是针对文件句柄IO而言的，并不是针对epoll句柄的。
        if (epi->event.events & EPOLLEXCLUSIVE)
            add_wait_queue_exclusive(whead, &pwq->wait);
        else
            add_wait_queue(whead, &pwq->wait);
    }
}
```

* **文件poll操作的作用**

文件的poll操作由ep_item_poll函数实现，对于tcp socket来说，函数调用关系如下：

```c
static inline unsigned int ep_item_poll(struct epitem *epi, poll_table *pt)
{
	pt->_key = epi->event.events;

	return epi->ffd.file->f_op->poll(epi->ffd.file, pt) & epi->event.events;
}
// 在socket文件中，上面epi->ffd.file->f_op->poll由如下函数实现
static const struct file_operations socket_file_ops = {
	// ...
	.poll =		sock_poll,
	// ...
};
/* No kernel lock held - perfect */
static unsigned int sock_poll(struct file *file, poll_table *wait)
{
	unsigned int busy_flag = 0;
	struct socket *sock;
	/*
	 *      We can't return errors to poll, so it's either yes or no.
	 */
	sock = file->private_data;

	if (sk_can_busy_loop(sock->sk)) {
		/* this socket can poll_ll so tell the system call */
		busy_flag = POLL_BUSY_LOOP;

		/* once, only if requested by syscall */
		if (wait && (wait->_key & POLL_BUSY_LOOP))
			sk_busy_loop(sock->sk, 1);
	}
	return busy_flag | sock->ops->poll(file, sock, wait);
}
// 在tcp socket中，sock->ops->poll由如下函数实现
const struct proto_ops inet_stream_ops = {
	// ...
	.poll		   = tcp_poll,
	// ...
};
unsigned int tcp_poll(struct file *file, struct socket *sock, poll_table *wait);
// 如果是epoll_inssert调用的ep_item_poll，tcp_poll中就会调用上面说的ep_ptable_queue_proc函数
```

ep_item_poll主要有两个功能：

1. 把epoll_entry挂文件的等待队列上，上文已说明；

2. 检查当前文件哪些事件到来了。

   用户态调用epll_wait睡眠时，实际上会睡眠在内核函数ep_poll，ep_poll被唤醒后，会往用户态拷贝收到的事件信息，最终会调用ep_item_poll来获取监听的文件来了哪些事件，而此时ep_send_events_proc函数中通过init_poll_funcptr(&pt, NULL);设置的回调为空，所以只会获取事件不会再次挂socket等待队列。

   因为epoll_insert时也会调用ep_item_poll，所以epoll_insert时，不仅会把epoll_entry挂文件的等待队列上，也会检测当前文件监控的事件是否到来，如果到来了会唤醒相同epoll句柄下等待的相关线程。

#### 事件发生，唤醒相关文件句柄睡眠队列的entry，调用其回调

事件发生后，比如监听的tcp socket上来了请求，内核协议栈完成了三次握手，此socket可以accept了，既可读了，会依次调用挂在此socket的等待队列上的entry的回调函数func，之前ep_insert时挂上了一个epoll_entry，回调函数是ep_plll_callback，调用逻辑如下：

```c
（TCP收包 / 连接到达）
  └─ sk->sk_wq 被 wake_up
       └─ ep_poll_callback(wait, mode, sync, key)   // 遍历唤醒时调用每个entry的func
            ├─ epi = ep_item_from_wait(wait)        // 从 entry 反查出 epitem
            ├─ ep = epi->ep                          // 反查出所属 epoll
            ├─ spin_lock(&ep->lock)
            ├─ if (key & epi->event.events)          // 是我们关心的事件吗
            │     list_add_tail(&epi->rdllink, &ep->rdllist)  // ★放入就绪链表
            └─ if (waitqueue_active(&ep->wq))
                  wake_up_locked(&ep->wq)            // ★唤醒阻塞在 epoll_wait 的进程
```

ep_poll_callback的实现如下：

```c
static int ep_poll_callback(wait_queue_t *wait, unsigned mode, int sync, void *key)
{
    unsigned long flags;
    struct epitem *epi = ep_item_from_wait(wait);
    struct eventpoll *ep = epi->ep;
    // 这个lock比较关键，操作“就绪链表”相关的，均需要这个lock，以防丢失事件。
    spin_lock_irqsave(&ep->lock, flags);
    // 如果发生的事件我们并不关注，则不处理直接返回即可。
    if (key && !((unsigned long) key & epi->event.events))
        goto out_unlock;

    // 实际将发生事件的epitem加入到“就绪链表”中。
    if (!ep_is_linked(&epi->rdllink)) {
        list_add_tail(&epi->rdllink, &ep->rdllist);
    }
    // 既然“就绪链表”中有了新成员，则唤醒阻塞在epoll_wait系统调用的task去处理。注意，如果本来epi已经在“就绪队列”了，这里依然会唤醒并处理的。
    if (waitqueue_active(&ep->wq)) {
        wake_up_locked(&ep->wq);
    }

out_unlock:
    spin_unlock_irqrestore(&ep->lock, flags);
    // ...
}
```

**只会唤醒一个睡眠线程**

在epoll_wait调用ep_poll时，会把当前线程添加到epoll的等待队列上，添加时使用__add_wait_queue_exclusive(&ep->wq, &wait);，给加入的节点添加了一个WQ_FLAG_EXCLUSIVE标记，当ep_poll_callback调用wake_up_locked(&ep->wq);唤醒等待队列上的睡眠线程时，节点有WQ_FLAG_EXCLUSIVE标记，所以只会唤醒一个睡眠线程。

#### epoll等待队列的task被唤醒，搜集并上报数据

用户态线程睡眠在epoll_wait函数，内核态是ep_poll函数，调用逻辑如下：

```c
sys_epoll_wait(epfd, events, maxevents, timeout)
  └─ ep_poll(ep, events, maxevents, timeout)
       │
       ├─ if (!ep_events_available(ep)) {           // rdllist 为空 → 睡眠
       │     __add_wait_queue_exclusive(&ep->wq, &wait)   // 挂到 ep->wq
       │     for(;;){ set_current_state(TASK_INTERRUPTIBLE);
       │              schedule_hrtimeout_range(...) }     // 让出CPU，等链3唤醒
       │     __remove_wait_queue(&ep->wq, &wait)
       │  }
       │
       └─ ep_send_events(ep, events, maxevents)     // 被唤醒后收割
             └─ ep_scan_ready_list(ep, ep_send_events_proc, &esed)
                  │   // 遍历 rdllist，对每个 epi 执行回调 ep_send_events_proc:
                  ├─ list_del_init(&epi->rdllink)          // 先摘下
                  ├─ revents = ep_item_poll(epi, &pt)      // ★真正获取事件类型
                  ├─ __put_user(revents, &uevent->events)  // 拷贝到用户态
                  ├─ __put_user(epi->event.data, ...)
                  └─ if (!(epi->event.events & EPOLLET))   // LT模式
                        list_add_tail(&epi->rdllink, &ep->rdllist)  // 重新放回，下次继续通知
                  // 结束后若 rdllist 仍非空且有人在等 → wake_up(&ep->wq)  (LT惊群根源)
```

ep_poll函数实现如下：

```c
static int ep_poll(struct eventpoll *ep, struct epoll_event __user *events,
           int maxevents, long timeout)
{
    unsigned long flags;
    wait_queue_t wait;

    // 当前没有事件才睡眠
    if (!ep_events_available(ep)) {
        init_waitqueue_entry(&wait, current);
        __add_wait_queue_exclusive(&ep->wq, &wait);
        for (;;) {
            set_current_state(TASK_INTERRUPTIBLE);
            ...// 例行的schedule timeout
        }
        __remove_wait_queue(&ep->wq, &wait);
        set_current_state(TASK_RUNNING);
    }
    // 往用户态上报事件，即那些epoll_wait返回后能获取的事件。
    ep_send_events(ep, events, maxevents);
}
```

其中关键在ep_send_events，这个函数实现了非常重要的逻辑，包括LT和ET的逻辑，大致流程如下：

```c
ep_scan_ready_list()
{
    // 遍历“就绪链表”
    ready_list_for_each() {
        // 将epi从“就绪链表”删除
        list_del_init(&epi->rdllink);
        // 实际获取具体的事件。
        // 注意，睡眠entry的回调函数只是通知有“事件”，具体需要每一个文件句柄的特定poll回调来获取。
        revents = ep_item_poll(epi, &pt);
        if (revents) {
            if (__put_user(revents, &uevent->events) ||
                __put_user(epi->event.data, &uevent->data)) {
                // 如果没有完成，则将epi重新加回“就绪链表”等待下次。
                list_add(&epi->rdllink, head);
                return eventcnt ? eventcnt : -EFAULT;
            }
            // 如果是LT模式，则无论如何都会将epi重新加回到“就绪链表”，等待下次重新再poll以确认是否仍然有未处理的事件。这也符合“水平触发”的逻辑，即“只要你不处理，我就会一直通知你”。
            if (!(epi->event.events & EPOLLET)) {
                list_add_tail(&epi->rdllink, &ep->rdllist);
            }
        }
    }
    // 如果“就绪链表”上仍有未处理的epi，且有进程阻塞在epoll句柄的睡眠队列，则唤醒它！(这将是LT惊群的根源)
    if (!list_empty(&ep->rdllist)) {
        if (waitqueue_active(&ep->wq))
            wake_up_locked(&ep->wq);
    }
}
```

### ET和LT模式

- LT水平触发
  如果事件来了，不管来了几个，只要仍然有未处理的事件，epoll都会通知你。
- ET边沿触发
  如果事件来了，不管来了几个，你若不处理或者没有处理完，除非下一个事件到来，否则epoll将不会再通知你。

#### LT模式连续通知的原因

在上文的ep_scan_ready_list大致流程中，可以看到，如果是LT模式，有事件到来的epi会被重新加到就绪列表，最后判断，如果就绪列表不为空，会再次唤醒一个等待队列中的线程。

所以就会出现这样一种现象：

使用同一个epoll文件句柄的多个线程睡眠在epoll_wait，当事件到达时，线程1会被唤醒，线程1会唤醒线程2、线程2唤醒线程x。。。直到事件被全部处理，线程无法在ep_scan_ready_list中调用ep_item_poll获取到事件，连续唤醒终止。

## nginx的惊群问题

nginx使用多进程，每个进程都会通过epoll_create创建自己的epoll句柄，当各进程监控同一个被listen的socket时，会出现惊群（只有同一个epoll句柄下，才会只唤醒一个epoll_wait线程，不同epoll句柄，会出现惊群）。

**nginx的解决方法**

旧版本nginx（1.11.2及之前版本）默认处理方法，对listen的socket的fd加锁访问，同一时间内只有一个进程会监控这个lfd，所以当这个lfd可以被accept时，只会唤醒一个进程，此进程唤醒后，会通过accpet获取到新连接的句柄，然后停止监控这个lfd，并解锁，其他线程可以抢这个锁，谁抢到谁就监控这个lfd。通过此方法，就可以避免惊群。

新版本linux内核（4.5，但el7的3.10内核可用，因为红帽把新版本内核特性移植到3.10的内核），支持多进程的epoll排他性唤醒，只需要在监控的事件上添加EPOLLEXCLUSIVE，这样有独立的epoll句柄的多个进程监控同一个文件，也只会唤醒一个进程。如果内核支持，nginx默认使用此方法。

socket添加SO_REUSEPORT。每个 worker 进程创建自己独立的 listen socket（各有独立的 sk_wq），内核用四元组 hash 把新连接分散到不同的 listen socket。这样根本不存在"N 个进程共享同一个 socket 队列"，从源头避免惊群，还能做负载均衡。这个需要改nginx配置才能实现（1.9.1及之后版本支持）。





















## 参考链接

[再谈Linux epoll惊群问题的原因和解决方案-CSDN博客](https://blog.csdn.net/dog250/article/details/80837278)