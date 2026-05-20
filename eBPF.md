# eBPF

## eBPF 在性能监控方面的应用

eBPF 允许用户态代码编译成BPF汇编并通过安全检查后，直接在内核态运行，可使用
ftrace 监控任意kernel function的进入和退出，搭配eBPF的时间helper程序，可以对
单个内核function进行计时，通过eBPF map数据结构导出给用户态程序做后续分析。

例如bcc-tools里面的https://github.com/iovisor/bcc/blob/master/tools/cpudist.py
通过hook到`finish_task_switch()` 来记录每个内核task在CPU运行时间长度来分析性能。

相对于perf基于tracepoint和中断的性能监控，eBPF可以对内核进行更加细粒度的监控，
但需对内核有很深的理解。

eBPF还可以用uprobe hook到任意用户态程序的function出入口。

## eBPF XDP和DPDK的区别

让eBPF加载到网卡的XDP上后，该eBPF程序会在每次网卡收到数据包收到后执行，
此时sk_buff还没有创建，程序可以返回XDP_PASS, XDP_DROP， XDP_TX 和XDP_REDIRECT。
PASS 是将包传给内核进一步处理ip, tcp，等等。
DROP 是直接丢弃，内核不处理。
TX 是将包重新发到网卡的发送端。可以直接修改收到数据包的缓存区，然后要求网卡发送，
这样可以直接绕过内核后续的sk_buff创建，内存复制，协议分析，traffic control等等
耗时操作。由于eBPF代码限制极其严格，对包的小改动，可以使用PASS和TX来实现。
更多时候用的是XDP_REDIRECT，把包发给用户态的XDP socket，完全由用户态处理，类似
DPDK。

和DPDK的区别是，eBPF内核态程序可以决定哪些包交给用户态，哪些包交给内核态，
所以依然可以使用Linux的各种调试工具。而DPDK把RX/TX寄存器都给用户态了，用户态需
要自行处理全部任务，调试极其困难，而且DPDK对网卡和CPU要求很高。

XDP还可以在内核开始处理协议栈前就把数据包丢弃和修改了，这个在TCP SYN flood, TCP
ACK flood，UDP flood方面可以提供远高于DPDK以及内核处理的性能。Cloudflar AWS
都有各自的基于eBPF的DDOS防御服务(闭源)。

## eBPF性能开销

XDP开销很小，其他hook要等待内核相应模块处理完才能调用。若无复杂BPF map数据处理，
性能开销可以忽略不计，在我（Gris）的测试中，用XDP通过记录前序TCP连接的sequence
number来丢弃非法的TCP ACK DDOS攻击时，当TCP ACK数据包以40MiB/s(虚拟机软软网桥数
据极限1million pps）到达时，CPU开销为1%，同TCP端口的用户态服务无延迟影响。

perf研发Brendan Gregg在其wiki中提到cpudist的eBPF大概有6-15%的性能损失,
这个性能损失主要是上下文切换和BPF map数据处理开销。

## eBPF 安全监控领域

除了eBPF可以用ftrace/uprobe hook到任意进程，eBPF还可连接tc(traffic control)和
LSM(Linux Security Module)的hook，tc监控网络进出包，LSM监控文件读写，文件
系统挂载，socket行为，syscall。LSM还可以通过返回EPERM来拒绝指定请求。

注：XDP只能拿到ingress的包，tc可以拿到双向，而且更多helper，但性能要差点，
因为内核要处理完协议栈才能到tc层，XDP只要网卡收包结束就运行。

## 介绍一下eBPF BTF

早期的eBPF需要内核的debug包，用于将eBPF程序中的变量名，function名，参数名等
翻译成内存偏移地址，类似链接过程。
BTF功能将这些地址信息封装在/sys/kernel/btf 目录，方便eBPF加载程序在加载前
不依耐debug包就可以完成地址偏移修正，实现Co-RE(Compile once run everywhere)。

但如果内核出现跨数据结构成员移动或者数据结构删除，
BTF也不能正确找到地址偏移信息。

现在go写的libbpf和Rust的aya都默认使用BTF，无需运行时编译。

## eBPF如何和用户态交换数据

eBPF程序可以绑定给某个PID，通过制定BPF map来共享数据，eBPF map提供Array,
HashMap, LPM(longest prefix match, 给路由匹配用的), LRU(Least Recently Used)，
ringbuffer等数据结构，方便用户态和内核态通讯。

Ringbuffer是lock-free的，非常适合eBPF内核态与用户态程序高速通讯。

eBPF内核程序也可以pin到/sys/fs/bpf/里的新创建的文件，这时eBPF map也是绑定到这个
目录里的某个文件，这样用户态程序可以退出后，内核态继续运行，并允许用户态程序后
续通过/sys/fs/bpf向内核态程序发送指令而不用保留daemon。删除/sys/fs/bpf/对应的文
件就可以卸载 eBPF内核程序。

## 性能调优流程

用perf top，看哪个内核进程耗费最多CPU时间。

用perf record收集并生成火焰图来检查那个function耗费最多CPU时间。

用bcc的cpudist检查CPU是不是在等待指定off-cpu task(因为off-CPU task不会在前两步
中出现）, 如DMA(net io, filesystem io) 或者内核态内存和用户态内存复制
(`copy_from_iter_full()`)。 (io_uring, RDMA可以帮助内核进行zero-copy的内存映射)

最后用eBPF根据前面的结论监控制定内核程序或者用户态程序开销。
