
**1. 框架**（异常类的层级及分类、常用方法）

**2. 关键字**（try...）

**3. 异常处理机制**（抛出异常、捕获异常、异常链）

**4. 常见异常**

***

# 框架

Java 中的异常都是基于 C++ 基础之上的。并非所有异常都定义在 java.lang 包中的

Java 异常框架如下：

_**注意：异常和错误的区别：异常能被程序本身可以处理，错误是无法处理。**_

**1. Throwable**

　　Throwable是 Java 语言中所有错误或异常的超类。

　　Throwable包含两个子类: Error 和 Exception。它们通常用于指示发生了异常情况。

　　Throwable包含了其线程创建时线程执行堆栈的快照，它提供了printStackTrace()等接口用于获取堆栈跟踪数据等信息。

　　在 Throwable 中只有三个基本的异常类提供了带 cause 参数的构造器，分别是 Exception、Error、RuntimeException，如果要链接其他类型的异常类，应该使用 initCause() 方法

**２. Error**

　　它用于指示合理的应用程序不应该试图捕获的严重问题，大多数错误与代码编写者执行的操作无关，而表示代码运行时 JVM（Java 虚拟机）出现的问题。例如，Java虚拟机运行错误（Virtual MachineError），当 JVM 不再有继续执行操作所需的内存资源时，将出现 OutOfMemoryError。这些异常发生时，Java虚拟机（JVM）一般会选择线程终止。

　　这些错误表示故障发生于虚拟机自身、或者发生在虚拟机试图执行应用时，如Java虚拟机运行错误（Virtual MachineError）、类定义错误（NoClassDefFoundError）等。这些错误是不可查的，因为它们在应用程序的控制和处理能力之 外，而且绝大多数是程序运行时不允许出现的状况。对于设计合理的应用程序来说，即使确实发生了错误，本质上也不应该试图去处理它所引起的异常状况。在 Java中，错误通过Error的子类描述。

　　它用于表示编译时和系统错误（**除非特殊情况，一般不用关心？**）——《Java 编程思想》

　　和RuntimeException一样，编译器也不会检查Error。

**３. Exception**

　　它指出了合理的应用程序想要捕获的条件，是可以被抛出的基本异常。

　　是所有基本异常的基类

**4. RuntimeException**

　　是 Exception 子类，但属于 unchecked excepiton。RuntimeException 类及其子类表示“JVM 常用操作”引发的错误，即那些可能在 Java 虚拟机正常运行期间抛出的异常。

　　编译器不会检查RuntimeException异常。例如，若试图使用空值对象引用、除数为零或数组越界，则分别引发运行时异常（NullPointerException、ArithmeticException）和 ArrayIndexOutOfBoundException。RuntimeException是ArithmeticException的超类。当代码发生除数为零的情况时，倘若既"没有通过throws声明抛出ArithmeticException异常"，也"没有通过try...catch...处理该异常"，也能通过编译。这就是我们所说的"编译器不会检查RuntimeException异常"！


　　如果代码会产生RuntimeException异常，则需要通过修改代码进行避免。例如，若会发生除数为零的情况，则需要通过代码避免该情况的发生！

**_Java将可抛出(_Throwable_)的结构分为三种类型：被检查的异常(_Checked Exception_)，不可查异常(_unchecked Exception_)。其中不可查异常又分为运行时异常(_RuntimeException_ 及其子类)和错误(_Error_)._**

* 运行时异常

　　定义: RuntimeException及其子类都被称为运行时异常。如NullPointerException(空指针异常)、IndexOutOfBoundsException(下标越界异常)等

　　特点: Java编译器不会检查它。也就是说，当程序中可能出现这类异常时，既可以选择捕获处理或用 throws 抛出，也可以不处理，都能编译通过。例如，除数为零时产生的ArithmeticException异常，数组越界时产生的IndexOutOfBoundsException异常，fail-fail机制产生的ConcurrentModificationException异常等，都属于运行时异常。

　　虽然Java编译器不会检查运行时异常，但是我们也可以通过throws进行声明抛出，也可以通过try-catch对它进行捕获处理。

　　如果产生运行时异常，则需要通过修改代码来进行避免。例如，若会发生除数为零的情况，则需要通过代码避免该情况的发生！

* 被检查的异常

　　定义: Exception类本身，以及Exception的子类中除了 RuntimeException 及其子类之外的其它子类都属于被检查异常。

　　特点: Java编译器会检查它。此类异常，要么通过throws进行声明抛出，要么通过try-catch进行捕获处理，否则不能通过编译。例如，CloneNotSupportedException就属于被检查异常。当通过clone()接口去克隆一个对象，而该对象对应的类没有实现Cloneable接口，就会抛出CloneNotSupportedException异常。

　　自定义异常也是 checked Exception

　　被检查异常通常都是可以恢复的。？？？

* 错误

　　定义: Error类及其子类。

　　特点: 和运行时异常一样，编译器也不会对错误进行检查。

　　当资源不足、约束失败、或是其它程序无法继续运行的条件发生时，就产生错误。程序本身无法修复这些错误的。例如，VirtualMachineError就属于错误。

　　按照Java惯例，我们是不应该是实现任何新的Error子类的！

_**对于上面的3种结构，我们在抛出异常或错误时，到底该哪一种？《Effective Java》中给出的建议是：对于可以恢复的条件使用被检查异常，对于程序错误使用运行时异常。**_

# 常见异常

[OutOfMemoryError和StackOverflowError](http://arthur503.github.io/blog/2013/10/10/Java-OutOfMemoryError-and-StackOverflowError.html)