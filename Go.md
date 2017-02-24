## Go 参数
 - GOGC:A collection is triggered when the ratio of freshly allocated data to live data remaining after the previous collection reaches this percentage. 默认100，即增长100%时才会触发GC
 - GOTRACEBACK: see https://golang.org/pkg/runtime 打印stack of goroutine, 具体控制见文档中的参数说明
 - GODEBUG: 控制运行时debug的输出，包括资源分配、GC情况，goroutine及进程和线程状态等。具体参数见 https://golang.org/pkg/runtime

## 运行时
 - Go是通过在编译器里做逃逸分析（escape analysis）来决定一个对象放栈上还是放堆上：不逃逸的对象放栈上，可能逃逸的放堆上。（但是否可以在编写代码时通过特定的语义表达讲对象分配在stack还是heap？待验证. please share your opinion）
 - 栈：每次执行函数调用时Go的runtime都会进行检测，若当前栈的大小不够用，则会触发“中断”，从当前函数进入到Go的运行时库，Go的运行时库会保存此时的函数上下文环境，然后分配一个新的足够大的栈空间，将旧栈的内容拷贝到新栈中，并做一些设置，使得当函数恢复运行时，函数会在新分配的栈中继续执行，仿佛整个过程都没发生过一样，这个函数会觉得自己使用的是一块大小“无限”的栈空间。