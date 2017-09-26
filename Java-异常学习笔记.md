
**1. 框架**（异常类的层级及分类、常用方法）

**2. 关键字**（try...）

**3. 异常处理机制**（抛出异常、捕获异常、异常链）

**4. 常见异常**

***

# 框架

Java 中的异常都是基于 C++ 基础之上的。并非所有异常都定义在 java.lang 包中的

Java 异常框架如下：

**1. Throwable**

　　Throwable是 Java 语言中所有错误或异常的超类。

　　Throwable包含两个子类: Error 和 Exception。它们通常用于指示发生了异常情况。

　　Throwable包含了其线程创建时线程执行堆栈的快照，它提供了printStackTrace()等接口用于获取堆栈跟踪数据等信息。

　　在 Throwable 中只有三个基本的异常类提供了带 cause 参数的构造器，分别是 Exception\Error\RuntimeException，如果要链接其他类型的异常类，应该使用 initCause() 方法

**２. Error**

　　它用于指示合理的应用程序不应该试图捕获的严重问题，大多数这样的错误都是异常条件。

　　它用于表示编译时和系统错误（**除非特殊情况，一般不用关心？**）——《Java 编程思想》

　　和RuntimeException一样，编译器也不会检查Error。

**３. Exception**

　　它指出了合理的应用程序想要捕获的条件，是可以被抛出的基本异常。

　　是所有基本异常的基类



　　

