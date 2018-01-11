### Intel Pin介绍
Intel Pin是Intel推出的一款二进制程序的插桩分析工具。

---

### 安装Pin
[官网](https://software.intel.com/en-us/articles/pin-a-dynamic-binary-instrumentation-tool)<br>
[Downloads](http://software.intel.com/sites/landingpage/pintool/downloads/pin-3.5-97503-gac534ca30-gcc-linux.tar.gz)<br>
[Manual](http://software.intel.com/sites/landingpage/pintool/docs/97503/Pin/html)<br>
[PinCRT](http://software.intel.com/sites/landingpage/pintool/docs/97503/PinCRT/html)<br>

---

### Pin与Pintool
在3.5的[Manual](http://software.intel.com/sites/landingpage/pintool/docs/97503/Pin/html)中有很多的例子，基本涵盖了各个模块的基本用法，可以首先尝试例子程序。<br>
```
cd source/tools/ManualExamples
make all TARGET=intel64
```
要构建单独的例子程序，可以<br>
```
cd source/tools/ManualExamples
make obj-intel64/inscount0.so TARGET=intel64
```
例如`inscount0.cpp`最终会生成`inscount0.so`这个库，这个so即成为pintool，pin的主程序可以利用这个pintool中的代码来对程序进行插桩分析，运行<br>
```
../../../pin -t obj-intel64/inscount0.so -o inscount0.log -- /bin/ls
```
则可以对`/bin/ls`这个程序使用inscount0.so这个pintool进行分析，最后输出结果，pin的使用方式为<br>
```
pin [OPTION] [-t <tool> [<toolargs>]] -- <command line>
```
`-t`之后接pintool的so文件，之后接传递给pintool的参数，在`--`之后接需要进行分析的程序以及它的参数。

---

### 插桩分析基本流程
插桩(Instrumentation)就是在程序运行时在程序自身代码中插入一定分析代码的过程，在Manual提到从概念上来说插桩的流程包含两个部分：
* 确定需要插桩的代码的机制
* 插桩之后需要执行的分析代码

---

### 最基础的例子：程序计数
我们可以看一下`inscount0.cpp`这个程序的内容
```
#include <iostream>
#include <fstream>
#include "pin.H"

ofstream OutFile;

// The running count of instructions is kept here
// make it static to help the compiler optimize docount
static UINT64 icount = 0;

// This function is called before every instruction is executed
VOID docount() { icount++; }
    
// Pin calls this function every time a new instruction is encountered
VOID Instruction(INS ins, VOID *v)
{
    // Insert a call to docount before every instruction, no arguments are passed
    INS_InsertCall(ins, IPOINT_BEFORE, (AFUNPTR)docount, IARG_END);
}

KNOB<string> KnobOutputFile(KNOB_MODE_WRITEONCE, "pintool",
    "o", "inscount.out", "specify output file name");

// This function is called when the application exits
VOID Fini(INT32 code, VOID *v)
{
    // Write to a file since cout and cerr maybe closed by the application
    OutFile.setf(ios::showbase);
    OutFile << "Count " << icount << endl;
    OutFile.close();
}

/* ===================================================================== */
/* Print Help Message                                                    */
/* ===================================================================== */

INT32 Usage()
{
    cerr << "This tool counts the number of dynamic instructions executed" << endl;
    cerr << endl << KNOB_BASE::StringKnobSummary() << endl;
    return -1;
}

/* ===================================================================== */
/* Main                                                                  */
/* ===================================================================== */
/*   argc, argv are the entire command line: pin -t <toolname> -- ...    */
/* ===================================================================== */

int main(int argc, char * argv[])
{
    // Initialize pin
    if (PIN_Init(argc, argv)) return Usage();

    OutFile.open(KnobOutputFile.Value().c_str());

    // Register Instruction to be called to instrument instructions
    INS_AddInstrumentFunction(Instruction, 0);

    // Register Fini to be called when the application exits
    PIN_AddFiniFunction(Fini, 0);
    
    // Start the program, never returns
    PIN_StartProgram();
    
    return 0;
}
```
这个程序给出了一般pintool的基本框架，在main函数中首先调用`PIN_Init`初始化，之后就可以使用`INS_AddInstrumentFunction`注册一个插桩函数，在原始程序的每条指令被执行前，都会进入`Instruction`这个函数中，其第2个参数为一个额外传递给Instruction的参数，即对应`VOID *v`这个参数，这里没有使用。而Instruction接受的第一个参数为`INS`结构，用来表示一条指令。

最后又注册了一个程序退出时的函数`Fini`，接着就可以使用`PIN_StartProgram`启动程序了。

---

### 回调函数模式
可以看到，上面`inscount0.cpp`这个pintool插桩的对象就是所有指令。pintool在编写中将比较多的使用回调函数的机制，譬如在每条指令之前回调`Instruction`函数。而在`Instruction`函数的内部又使用`INS_InsertCall`注册了一个函数`docount`，意为在指令执行之前插入一个对`docount`函数的调用。注意`INS_InsertCall`是一个变参函数，前3个参数分别为指令，插入的时机（`这里IPOINT_BEFORE`表示之前）以及函数指针（转为`AFUNPTR`类型），在之后就可以指定传给函数的参数，并以`IARG_END`结尾，这里没有指定参数，直接调用。而`docount`的作用即是将一个全局变量加1，以达到统计执行指令条数的目的。

故此处插桩的分析代码即是将指令数加1。