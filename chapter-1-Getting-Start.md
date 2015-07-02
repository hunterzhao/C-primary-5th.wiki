### 1.2 Standard Input and Output
什么是流？
> iostream library are two types named istream and ostream, which represent input and output streams,respectively. A stream is a sequence of characters read from or written to an IO device. The term stream is intended to suggest that the characters are generated, or consumed, sequentially over time.

istream object 包括 cin
ostream object 包括 cout cerr clog

输入输出案例分析

`std::cout << "Enter two numbers:" << std::endl;`

输出运算符<< 左边参数必须为ostream object 右边参数是待输出的值 运算符返回值为左边的object
接着成为第二个<< 运算符的左边参数，接着右边参数 endl

**endl的作用** has the effect of ending the current line and flushing the buffer
associated with that device

**namespace的作用** Namespaces allow us to avoid inadvertent collisions between the names we define and uses of those same names inside a library. side effect（副作用）when we use a name from the library, we must say explicitly that we want to use the name from the std
namespace.

**:: scope operator**  std::cout we want to use the name cout that is defined in the namespace std

###1.3 Kinds of Comments in C++
// single-line comment
/* */ comment pairs
one comment pair cannot appear inside another 多行注释不允许嵌套
everything inside a single-line comment is ignored including nested comment pairs 

习题 1.8：

`std::cout << "/*";
std::cout << "*/";
std::cout << /* "*/" */;
std::cout << /* "*/" /* "/*" */;`

冒号与/**/ 谁先出现，谁的优先级高，直到自己的结束符出现
### 1.4 Flow of Control
未知数量的求和方式
`while (std::cin >> value)
sum += value; // equivalent to sum = sum + value
std::cout << "Sum is: " << sum << std::endl;`

使用istream作为判断条件
> An istream becomes invalid when we hit end-of-file or encounter
> an invalid input, such as reading a value that is not an integer. An istream that is in
> an invalid state will cause the condition to yield false.

### 1.5. Introducing Classes
使用一个类 我们需要知道三点
* what's its name?
* where is it defined?
* what operations does it support?

Every class defines a type. The type name is the same as the name of the class.可以像内置类型那样使用class定义的类型
成员函数 也可成为方法
A member function is a function that is defined as part of a class. Member functions are sometimes referred to as methods.