### 6.1. Function Basics
Arguments are the initializers for a function’s parameters 
we have no guarantees about the order in which arguments are evaluated. 
The compiler is free to evaluate the arguments in whatever order it prefers.

函数返回类型不能是数组类型，函数类型，但是可以返回指向数组和函数的指针或引用

names have scope , and objects have lifetimes
scop与lifetime
• The scope of a name is the part of the program’s text in which that name is
visible.
• The lifetime of an object is the time during the program’s execution that the
object exists.
the body of a function is a statement block. As usual, the block forms a new scope in which we can define variables
Objects that exist only while a block is executing are known as automatic objects
Parameters and variables defined inside a function body are referred to as local variables.

local static object
1.Local statics are not destroyed when a function ends; they are destroyed when the program terminates.
2.If a local static has no explicit initializer, it is value initialized (§ 3.3.1, p. 98),meaning that local statics of built-in type are initialized to zero.
函数声明可以不带参数 

### 6.2 Argument Passing
passed by reference passed by value

使用reference 传递 而不是传值

> It can be inefficient to copy objects of large class types or large containers. Moreover,
> some class types (including the IO types) cannot be copied. Functions must use
> reference parameters to operate on objects of a type that cannot be copied.

We can initialize an object with
a low-level const from a nonconst object but not vice versa, and a plain reference
must be initialized from an object of the same type.

int i = 42;
const int *cp = &i; // ok: but cp can't change i (§ 2.4.2 (p. 62))
const int &r = i; // ok: but r can't change i (§ 2.4.1 (p. 61))
const int &r2 = 42; // ok: (§ 2.4.1 (p. 61))
int *p = cp; // error: types of p and cp don't match (§ 2.4.2 (p. 62))
int &r3 = r; // error: types of r3 and r don't match (§ 2.4.1 (p. 61))
int &r4 = 42; // error: can't initialize a plain reference from a literal
we cannot pass a const object, or a literal, or an object that requires conversion to a plain reference parameter.
多维数组的传递
// matrix points to the first element in an array whose elements are arrays of ten ints
void print(int (*matrix)[10], int rowSize) { /* . . . */ }
declares matrix as a pointer to an array of ten ints.

We can also define our function using array syntax. As usual, the compiler ignores
the first dimension, so it is best not to include it:
Click here to view code image
// equivalent definition
void print(int matrix[][10], int rowSize) { /* . . . */ }
declares matrix to be what looks like a two-dimensional array. In fact, the parameter
is a pointer to an array of ten ints.


initializer_list 是一个模板类，可以自由的传递不定数量的对象
但是只能是const类型，不能修改initializer_list中的对象
例子：
void error_msg(initializer_list<string> il)
{
for (auto beg = il.begin(); beg != il.end(); ++beg)
cout << *beg << " " ;
cout << endl;
}
传initializer_list参数需要加上 { }
if (expected != actual)
   error_msg({"functionX", expected, actual});
else
    error_msg({"functionX", "okay"});

### 6.3 Return Type and the return Statement

千万不要返回local object的引用
const string &manip(){
}

返回列表
{
// . . .
// expected and actual are strings
if (expected.empty())
   return {}; // return an empty vector
else if (expected == actual)
   return {"functionX", "okay"}; // return list-initialized vector
else
   return {"functionX", expected, actual};
}

main 默认返回0 表示成功

返回 指向数组的指针

typedef int arrT[10]; // arrT is a synonym for the type array of ten ints

using arrtT = int[10]; // equivalent declaration of arrT; see § 2.5.1 (p. 68)

arrT* func(int i); // func returns a pointer to an array of ten ints

因为我们不能直接返回一个数组，所以定义一个指向这种类型数组的指针

As a concrete example, the following declares func without using a type alias:
      int (*func(int i))[10];
To understand this declaration, it can be helpful to think about it as follows:
* func(int) says that we can call func with an int argument.
* (*func(int)) says we can dereference the result of that call.
* (*func(int))[10] says that dereferencing the result of a call to func yields
* an array of size ten.
* int (*func(int))[10] says the element type in that array is int.

我们还可以这样返回数组类型
// fcn takes an int argument and returns a pointer to an array of ten ints
auto func(int i) -> int(*)[10];

int odd[] = {1,3,5,7,9};
int even[] = {0,2,4,6,8};
// returns a pointer to an array of five int elements
decltype(odd) *arrPtr(int i)
{
    return (i % 2) ? &odd : &even; // returns a pointer to the array
}

decltype 不会自动将数组转化为指针，所以必须要添加一个* 表示返回的是指针

### 6.4 Overloaded Functions
Overloaded functions must differ in the number or the type(s) of their parameters.It is an error for two functions to differ only in terms of their return types.

overloading 与 const
如果reference pointer指向的是const，则可以与非const类型重载

// functions taking const and nonconst references or pointers have different parameters
// declarations for four independent, overloaded functions
Record lookup(Account&); // function that takes a reference to Account
Record lookup(const Account&); // new function that takes a const reference
Record lookup(Account*); // new function, takes a pointer to Account
Record lookup(const Account*); // new function, takes a pointer to const

错误的重载
Record lookup(Phone*);
Record lookup(Phone* const); // redeclares Record lookup(Phone*)

因为const 类型的对象不能转化为非const类型，只能赋值给const类型

1.Because there is no conversion (§ 4.11.2, p. 162) from const, we can pass a const object (or a pointer to const) only to the version with a const parameter. 

2.Because there is a conversion to const, we can call either function on a nonconst object or a pointer to nonconst. However, as we’ll see in §6.6.1 (p. 246), the compiler will prefer the nonconst versions when we pass a nonconst object or pointer to nonconst.

### 6.5 Features for Specialized Uses
函数参数的默认初始化器

if a parameter has a default argument, all the parameters that follow it must also have default arguments.
只能忽略后面的参数

assert           for debug

assert(expr) check if the expression is true or terminate the program.

NDEBUG 打开关闭调试代码

### 6.6 Function Matching
## pointers to functions
// compares lengths of two strings

`bool lengthCompare(const string &, const string &);`

has type bool(const string&, const string&). To declare a pointer that can point at this function, we declare a pointer in place of the function name:

// pf points to a function returning bool that takes two const string references

`bool (*pf)(const string &, const string &);` // uninitialized

当我们使用一个函数的名字时，函数自动转化成为一个指针类型

赋值时可以加也可以不加取地址符&


返回方程
可以提前定义好函数类型

using F = int(int*, int); // F is a function type, not a pointer

using PF = int(*)(int*, int); // PF is a pointer type

1. PF f1(int); // ok: PF is a pointer to function; f1 returns a pointer to function
1. F f1(int); // error: F is a function type; f1 can't return a function
1. F *f1(int); // ok: explicitly specify that the return type is a pointer to function

也可以直接

`int (*f1(int))(int*, int);`


