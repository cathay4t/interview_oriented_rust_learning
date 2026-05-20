<!-- vim-markdown-toc GFM -->

* [Rust 面试常见问答](#rust-面试常见问答)
    * [Rust 和 C/C++ 的最大的区别](#rust-和-cc-的最大的区别)
    * [哪些场景适合Rust,哪些场景不适合Rust](#哪些场景适合rust哪些场景不适合rust)
    * [Rust的Move和Copy](#rust的move和copy)
    * [Rust中Send和Sync](#rust中send和sync)
    * [介绍一下Rust Async（异步编程）](#介绍一下rust-async异步编程)

<!-- vim-markdown-toc -->

# Rust 面试常见问答

## Rust 和 C/C++ 的最大的区别

在Rust，搬起石头砸自己的脚是不被编译器允许的，这个是Rust编译器的Feature。

在C，搬起石头砸自己的脚完全合法，如果被编译器阻止，这是编译器的Bug。

Rust有严格的内存所有权和借用规则，这门语言被设计成方便编译器检查代码，
而不是方便程序员写代码。
通过复杂的语法，编译器在编译时可以完全理解内存借用关系，确保内存安全和线程安全。
C/C++则没有这样的机制(C++ 也有ownership，但不强制使用），程序员需要手动管理内存，
容易出现内存泄漏、悬空指针以及多线程的race problem等问题。

Rust在不使用Smart Pointer的情况下，基本原则是Share is not mutable，就是说一旦
被引用，就不可修改。编译器会拦截违规行为。这个在链表的使用场景中尤为明显。链表
的插入因为引用的存在，无法修改被引用的节点，所以链表场景下，Rust
一般使用RefCell或者unsafe来推迟(RefCell)或者绕过(unsafe)编译器的内存检查。

注：Smart Pointer常用的有Rc, Arc, RefCell, Mutex，Box, OnceLock，看一下Rust文档
就知道是什么了。RefCell是runtime的内存所有权检查，违规就在runtime时panic。要慎
之又慎。

## 哪些场景适合Rust,哪些场景不适合Rust

Rust因为没有内存回收机制，可以提供几乎等同C的性能，加上内存安全和线程安全，
很适合用于系统级编程，在这个领域，数据结构，接口格式一旦确立，很少改变，
相对于对内存安全和性能要求，陡峭的Rust学习曲线可以提高代码改动门槛。

例如数据库和金融领域已经大量转向Rust了，因为他们对性能和安全的要求极高。

但对于需要频繁修改且对性能要求不高的场景，Rust很不适合，因为它的所有权和借
用规则会极大增加开发难度。例如AI领域，huggingface的tokenizer库，虽然是Python库，
但实际上全是Rust写的，性能优异，变动也少。而大部分transformer代码是Python代码，
只有少部分性能相关的是底层代码用C++。这样方便研究人员快速验证他们的想法。

## Rust的Move和Copy

赋值操作默认是Move, 表示所有权转移，内存地址可能会被编译器修改用于提高
内存访问效率，例如将一个大数组赋值给一个struct，编译器可能会基于连续内存访问性
能的考虑，把大数组原来的内存复制到struct的内存地址上，方便CPU预取，这样也解释
了为什么是Move而不是Assign。

Move操作导致的内存地址变更可以用Pin来指示编译器禁止内存移动，这个在Linux内核很
常见。内核有pin_init crate来实现封装这个功能。

对于整数变量，如果还是使用Move来转移所有权，性能会很差，反而直接复制数据结构的
值更快，这就是Copy。如果一个数据结构实现了Copy trait，赋值操作就会直接复制数据，
而不是用Move来转移所有权。要实现Copy，该数据结构必须所有成员都是Copy。

## Rust中Send和Sync

Send trait表示一个数据结构或者function可以安全的移动带其他线程。
例如Rc<T> 就不能实现Send trait，因为它内部有一个refcount，如果把某个Rc<T>移动
到其他线程，这样多个线程都会同时访问这个refcount，导致数据竞争和内存安全问题。
而Arc<T>就实现了Send，因为他是用原子数来管理refcount。

Sync trait表示一个数据结构或者function可以安全的被多个线程同时引用（只读）访问。
常用的是用Arc包裹Mutex锁(Arc<Mutex<T>>), 这样多个线程可以共享访问同一个数据结构，
并且通过Mutex来获取写权限，同时保证线程安全。

多线程共享数据，一般推荐遵循go的建议: Share by communicating。用mpsc等方式
来传递数据。

## 介绍一下Rust Async（异步编程）

在C 语言中，异步编程使用的是epoll()或者select()来监听多个fd(文件描述符），
通过事件编号来调用对应的callback函数来处理事件。如果要多线程的话，通常是每个线
程一个epoll()。内存访问安全由程序员自己保证。对于一系列事件的处理，程序员需要自
己维护一个状态机来记录事件的状态。

Rust的异步编程只在的std库里定义了Future trait 以及await/async等关键字和语法糖。

Future trait是要求一个数据结构实现poll()方法，返回是否Future已经到来，还是需要
继续等。而并没有定义下一次poll()何时发生，这个是由executor来决定的，executor
通过epoll()或者其他机制来socket fd, io fd, timer fd等事件的发生来决定下一次
poll()何时发生。

std库并没有定义任何Future的实现，让社区根据不同需求来实现这个executor。

当前用的最多的是tokio，借鉴了Go的goroutine（协程）的设计理念，当一个线程的
epoll过大时，tokio就会把这个线程的任务分发到其他线程上去执行，这也就解释了
为什么tokio的多线程模式需要Send trait。
