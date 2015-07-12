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

arrT* func(int i); // func returns a pointer to an array of five ints
