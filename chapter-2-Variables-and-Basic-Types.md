### 2.1 Primitive Built-in Types
编译器决定char 是 unsign char 还是 sign char 

如何选择类型？
* 如果确定是非负，选择unsign
* 使用int类型 short一般太短 long通常与int一样长，确是需要特别大的数，选择long long
* 因为char类型在不同的机器上可能是sign 也可能是unsign 所以不要用char bool 进行数学运算
* 浮点数运算使用double 比float精度高，速度快，long double 通常不需要

类型转换(convert)
* When we assign one of the nonbool arithmetic types to a bool object, the result is false if the value is 0 and true otherwise.
* When we assign a bool to one of the other arithmetic types, the resulting value is 1 if the bool is true and 0 if the bool is false.
* When we assign a floating-point value to an object of integral type, the value is truncated. The value that is stored is the part before the decimal point.
* When we assign an integral value to an object of floating-point type, the fractional part is zero. Precision may be lost if the integer has more bits than the floating-point object can accommodate.
* If we assign an out-of-range value to an object of unsigned type, the result is the remainder of the value modulo the number of values the target type can hold. For example, an 8-bit unsigned char can hold values from 0 through 255, inclusive. If we assign a value outside this range, the compiler assigns the remainder of that value modulo 256. Therefore, assigning –1 to an 8-bit unsigned char gives that object the value 255.
* If we assign an out-of-range value to an object of signed type, the result is undefined. The program might appear to work, it might crash, or it might produce garbage values.
signed int 怎么存？
0为非负数,1为负数
0000001 表示的是1
1000001 表示的是-1

### 2.2 Variables
初始化与赋值的重要概念的区别
> Initialization is not assignment. Initialization happens when a variable is given
> a value when it is created. Assignment obliterates an object’s current value
> and replaces that value with a new one.

初始化的方法

1. int units_sold = 0;
1. int units_sold = {0};
1. int units_sold{0};
1. int units_sold(0);

1. long double ld = 3.1415926536;
1. int a{ld}, b = {ld}; // error: narrowing conversion required
1. int c(ld), d = ld; // ok: but value will be truncated

默认初始化
默认初始化的变量的值由变量定义的位置决定他的值
如果定义在所有函数体外，则默认初始化为0 定义在函数体中的为未初始化 容易出现错误
类的初始化要看是否需要明确初始化，还是会提供一个默认初始化值
declaration and definition
> A declaration makes a name known to the program. A file that wants to use a name defined elsewhere includes a declaration for that name. A definition creates the associated entity.

两者的关系？
变量的定义的同时会声明，定义除了确定名字和类型，还指定了地址和初始值
有时候为了只声明不定义，需要添加extern 关键字，并不初始化
不允许对外部变量进行初始化

`extern double pi = 3.1416; // definition error`

Variables must be defined exactly once but can be declared many times.

(a) int double = 3.14;   error
(b) int _;               ok
(c) int catch-22;        error
(d) int 1_or_2 = 1;      error
(e) double Double = 3.14; ok

作用域 （scope）
外作用域中定义声明的变量，内作用域中也可使用，也可以重新定义
在内作用域可以使用作用域操作符：：来调取被隐藏的外作用域变量，左操作数为空，默认为global scope

### 2.3 复合类型（compound types）
references and pointers
**引用不是对象**，而是已经存在的对象的别名
references 必须并只能被对象初始化，并且初始化后就不能再指向其他的对象，但可以初始化别的引用或对象
初始化的对象类型必须与引用类型相同。

指针可以被赋值和拷贝，可以在生命期内指向不同对象，与引用不同，指针不需要定义时必须初始化。
指针存有另一个对象的地址，可以通过地址操作符访问对象。
引用不是对象，也不没有地址，所以指针不能指向引用。
指针在初始化与赋值中，两边的类型必须保持一致
指针中可以存储以下四种类型：
* 1. It can point to an object.
* 2. It can point to the location just immediately past the end of an object.
* 3. It can be a null pointer, indicating that it is not bound to any object.
* 4. It can be invalid; values other than the preceding three are invalid.

三种获得空指针的方法
* int *p1 = nullptr; // equivalent to int *p1 = 0;
* int *p2 = 0; // directly initializes p2 from the literal constant 0
* int *p3 = NULL; // equivalent to int *p3 = 0; must #include cstdlib
注意：int zero=0; int * p=zero; 是错误的
空指针是valid的，invalid的指针不能用来当条件判断
两个指针都为空；都指向同一个对象；都指向同一个对象尾

void * pointers 没有指定类型的指针，通常用于处理内存

不能判断指针是否指向了有效的对象

`int* p1, p2; // p1 is a pointer to int; p2 is an int`

识别复合变量类型的方法是从右向左读，第一个类型就是变量类型，剩下的是变量指向的对象类型

the key difference between pointer and reference is that pointer is object and own address.reference is not object.

### 2.4 const Qualifier(限定词)
define a variable as a constant. any attempt to assign to var is an error and the variable must be initialized.

多重文件共享const变量，需要将变量定义为extern 类型

定义指向const对象的引用，

`const int &r1 = ci; // ok: both reference and underlying object are const`

引用可以被定义为const类型，可以绑定到非const类型，但是通过该const引用修改绑定的变量。
const 引用可以指向 对象，常量，或表达式
非常量的 引用的对象必须为左值。

指针与const
const 变量 只能由 const指针绑定
指向const 指针可以指向非const对象，但是不能通过指针修改对象

const指针（注意与指向const 的指针的区别）
int errNumb = 0;
int *const curErr = &errNumb; // curErr will always point to errNumb，we can use curErr to change the value of errNumb
const double pi = 3.14159;
const double *const pip = &pi; // pip is a const pointer to a const object

top-level const 表示 对象本身是const 不能修改指针本身的值
low-level const 表示 指针指向的对象是const 引用都是low-level
low-level const的指针只能被low-level const指针初始化 赋值，也只能给low-level const 赋值
top-level赋值中 const可以忽略
low-level const is never ignored. When we copy an object,both objects must have the same low-level const qualification

### 2.5 类型操作
typedef 或者 using using SI=Sales_item;//SI is a synonym for Sales_item
auto 从表达式结果解析类型。避免定义时判断变量类型
decltype(f()) sum = x; // sum has whatever type f returns

### 2.6 定义我们自己的数据结构
我们通过定义class 来定义自己的 数据结构
类中的名字必须独一无二，但是类外可以被重写，**类结束需要一个分号**

In-class initializers（类内部 初始化）
They must either be enclosed inside curly braces {} or follow an = sign. We may not specify an
in-class initializer inside parentheses().

头文件内容避免重复定义的方法
>  #ifdef is true if the variable
> has been defined, and #ifndef is true if the variable has not been defined. If the test is
> true, then everything following the #ifdef or #ifndef is processed up to the
> matching #endif.

 `#ifndef SALES_DATA_H`

 `#define SALES_DATA_H`

 `#include <string>`

 `struct Sales_data {`

 `std::string bookNo;`

 `unsigned units_sold = 0;`

 `double revenue = 0.0;`

 `};`

 `#endif`
