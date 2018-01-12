# Intel Pin 介绍
Pin是Intel公司开发的动态二进制插桩框架，可以用于创建基于动态程序分析工具，支持IA-32和x86-64指令集架构，支持windows和linux。

简单说就是Pin可以监控程序的每一步执行，提供了丰富的API，可以在二进制程序运行过程中插入各种函数，比如说我们要统计一个程序执行了多少条指令，每条指令的地址等信息。显然，这样我们对程序完全掌握了以后是可以做很多事的。比如对程序的内存使用检测，对程序的性能评估等。

# 如何使用Pin插桩
### Pin
认识Pin的最好方法是认为它是一个"_just in time_"(**JIT**)编译器。这个编译器的输入不是字节码而是普通的可执行文件。Pin截获这个可执行文件的第一条指令，产生新的代码序列。接着将控制流程转移到这个产生的序列。产生的序列基本上跟原来的序列是一样的，但是Pin保证在一个分支结束后重新获得控制权。重新获得控制权之后，Pin为分支的目标产生代码并且执行。Pin通过将所有产生的代码放在内存中，以便于重新使用这些代码并且可以直接从一个分支跳到另一个分支，这提高了效率。

在JIT模式，执行的代码都是Pin生成的代码。原始代码仅仅是用来参考。当生成代码时，Pin给用户提供了插入自己代码的机会（插桩）。

Pin的桩代码都会被实际执行的，不论他们位于哪里。大体上，对于条件分支存在一些异常，比如，如果一个指令从不执行，它将不会被插入桩函数。

### Pintools
概念上说，插桩包括两个组件：

* 决定在哪里插入什么代码的机制
* 插入点执行的代码

这两个组件分别是桩(_instrumentation_)和分析(_analysis_)代码。两个组件都在一个单独的可执行体，即Pintool。Pintools可以认为是在Pin中的插件，它能够修改生成代码的流程。

Pintool在Pin中注册一些桩回调函数，每当Pin生成新的代码时就调用回调函数。桩回调函数例程代表桩(_instrumentation_)组件。它可以检查将要生成的代码，捕获它的静态属性，并且决定是否需要以及在哪里插入调用来分析(_analysis_)函数。

分析(_analysis_)函数收集关于程序的数据。Pin保证整数和浮点指针寄存器的状态，在必要时会被保存和恢复，且允许传递参数给(分析)函数。

Pintool也可以注册一些事件通知回调例程(_routines_)，比如线程创建或fork，这些回调大体上用于数据收集或者初始化与清理。

### 意见
由于Pintool类似插件一样工作，所以它必须运行在Pin和被插桩程序的地址空间。这样，Pintool就能够访问程序的所有数据。它也跟程序共享文件描述符和其它进程信息。

Pin和Pintool从第一条指令开始控制程序。对于与共享库一起编译的可执行文件，这意味着动态加载和共享库对Pintool可见。

**当编写tools时，最重要的是调整分析代码而不是桩代码。因为桩代码只执行一次，但分析代码执行许多次。**

### 插桩粒度

如上所诉，Pin的插桩是JIT（实时）的。插桩发生在一段代码序列执行之前。我们把这种模式叫做跟踪插桩(_trace instrumentation_)。

跟踪插桩(_trace instrumentation_)让Pintool在可执行代码每一次执行时都能进行监视和插桩。trace通常开始于选中的分支目标并结束于一个无条件分支，包括调用(call)和返回(return)。Pin能够保证trace只在最上层有一个入口，但是可以有很多出口。如果在一个trace中发生分支，Pin从分支目标开始构造一个新的trace。Pin根据基本块(basic blocks, BBLs)分割trace。一个基本块是一个有唯一入口和出口的指令序列。基本块中的分支会开始一个新的trace也即一个新的基本块。通常为每个基本块而不是每条指令插入一个分析调用。减少分析调用的次数可以提高插装的效率。trace插装通过[TRACE_AddInstrumentFunction](https://software.intel.com/sites/landingpage/pintool/docs/97503/Pin/html/group__TRACE__BASIC__API.html#g0261da0abe384db4e2f97cd31cf986f7) API call实现。

注意，虽然Pin从程序执行中动态发现执行流，Pin的BBL与编译原理中的BBL定义不同。如，考虑生成下面的`switch`语句：
```
    switch(i)
    {
        case 4: total++;
        case 3: total++;
        case 2: total++;
        case 1: total++;
        case 0:
        default: break;
    }
```
它将会产生如下的指令（在IA-32架构上）
```
.L7:
        addl    $1, -4(%ebp)
.L6:
        addl    $1, -4(%ebp)
.L5:
        addl    $1, -4(%ebp)
.L4:
        addl    $1, -4(%ebp)
```
在经典的基本块中，每一个`addl`指令会成为一个单指令基本块。但是当不同的`switch cases`被执行时，Pin会产生不同的BBLs(当分支进入`.L7 case`时，BBL包含以上所有的四个指令；当分支进入`.L6 case`时，BBL包含后三个指令如此类推)。这就是说Pin的BBL与书上定义的BBL不一样。例如，这里当代码分支到`.L7`时，Pin只会产生1个BBL，但是有四个经典的基本块被执行。

Pin也会拆散其他指令为BBL，这些指令往往不被期望被拆散，比如cpuid,popf,和rep前缀的指令。因为rep前缀指令被视为隐循环，如果一个rep前缀指令不止迭代一次，在第一次迭代之后将会产生一个包含一个指令的BBL，所以这种情形会产生比你预期要多的基本块。

为了方便编写Pintool，Pin还提供了指令插桩模式(_instruction instrumentation_)，让Pintool可以监视和插桩每一条指令。本质上来说这两种模式是一样的，编写Pintool时不需要在为trace的每条指令反复处理。就像在trace插桩模式下一样，特定的基本块和指令可能会被生成很多次。指令插装通过 [INS_AddInstrumentFunction](https://software.intel.com/sites/landingpage/pintool/docs/97503/Pin/html/group__INS__INST__API.html#gad5fd5cdd6c1cd37e57a1264e93b0435) API call实现。

有时，进行不同粒度的插桩比trace更有用。对此，Pin提供了两种模式：镜像(_image_)和例程(_routine_)插桩。这些模式是通过缓存(_caching_)插桩要求来实现的，因此需要额外的空间开销，这些模式也称作提前(_ahead-of-time_)插桩。

镜像插桩(_Image instrumentation_)让Pintool在image第一次导入的时候对整个image进行监视和插桩。Pintool的处理范围可以是镜像中的每个块(_section，SEC_)，块中的每个例程(_routine, RTN_)，例程中的每个指令(_instruction, INS_)。插装可以在一个例程或者一条指令开始执行之前或者结束执行之后执行。镜像插装通过 [IMG_AddInstrumentFunction](https://software.intel.com/sites/landingpage/pintool/docs/97503/Pin/html/group__IMG__BASIC__API.html#g4867c865fcf260951b7d750aaaaa0007) API call实现。镜像插装依靠符号信息来判断例程的边界，因此需要在[PIN_Init](https://software.intel.com/sites/landingpage/pintool/docs/97503/Pin/html/group__PIN__CONTROL.html#g078bed712e6822f3b42a7b4815ba5c0a)之前调用[PIN_InitSymbols](https://software.intel.com/sites/landingpage/pintool/docs/97503/Pin/html/group__PIN__CONTROL.html#ga6749650a8dce7151075fcc9345f7bd9)。

例程插桩(_Routine instrumentation_)让Pintool在image第一次加载的时候监视和插桩整个例程。Pintool的处理范围可以是例程里的每条指令。这里没有足够的信息把指令归并成BBLs。插桩可以在一个例程或者一条指令开始执行之前或者结束执行之后执行。例程插桩使Pintool编写更方便地在镜像插桩过程中遍历image的各个sections和routines。

例程插桩通过[RTN_AddInstrumentFunction](https://software.intel.com/sites/landingpage/pintool/docs/97503/Pin/html/group__RTN__BASIC__API.html#g50b3794c06a99774ed62abec8ad3b173) API call实现。插桩在例程结束后不一定能可靠地工作，因为当最后出现调用时无法判断何时返回。

注意：在镜像插桩和例程插桩中，不可能知道一个例程是否真的被执行(因为这些插桩发生在镜像被载入时)。在跟踪插桩和指令插桩中，通过识别例程开始执行的指令，可以遍历只有被执行的例程的指令。请参考Pintool _Tests/parse_executed_rtns.cpp_。