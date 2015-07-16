数据抽象化 
抽象数据类型 无需知道对象中的成员 使用它的接口就可以
非抽象数据类型 用户可以直接访问成员，需要自己写操作

Member functions must be declared inside the class. Member  functions may be defined inside the class itself or outside the class body. Nonmember  functions that are part of the interface, such as add, read, and print, are declared and defined outside the class.
成员函数必须在类中声明，可以在类外定义
非成员的接口函数 声明定义在类外

By default, the type of this is a const pointer to the nonconst version of the
class type.

调用成员函数时，隐式调用了this
A  const following the parameter list indicates that this is a pointer to const. Member 
functions that use const in this way are const member functions.

Objects that are const, and references or pointers to const objects, may call only const member functions.

在类外定义成员函数

与类内的声明必须保持一致，

double Sales_data::avg_price() const {
  if (units_sold)
    return revenue/units_sold;
  else
    return 0;
}
因为有：： scope operator 所以函数体的scope与在类内相同

constructors 构造器
类控制对象初始化的方式是初始化一个 constructors
constructors 的作用就是初始化类成员，他在类被创建时运行
constructors 的名字与类名相同，但是没有返回值，可以被重载，他不会被声明为const类型，
定义const对象对构造函数的调用没有影响
如果没有显示定义一个constructors ，编译器会为我们隐式定义一个默认constructor

struct Sales_data {
// constructors added
Sales_data() = default;     如果类对象都存在初始化器
Sales_data(const std::string &s): bookNo(s) { }
Sales_data(const std::string &s, unsigned n, double p):
bookNo(s), units_sold(n), revenue(p*n) { }
Sales_data(std::istream &);
// other members as before
std::string isbn() const { return bookNo; }
Sales_data& combine(const Sales_data&);
double avg_price() const;
std::string bookNo;
unsigned units_sold = 0;
double revenue = 0.0;
};

copy assignment and destruction

对象发生复制： 初始化 返回一个对象 
赋值： 使用赋值运算符

默认的对象assignment是将对象中的每一个成员赋值给对应值

### 7.2 Access Control and Encapsulation
为了确保封装性，我们使用 access specifers

public:  accessile to all parts of the program.define the interface to class
private: accessible to function of the class but not to the code that uses the class

使用struct 定义类 默认的类型是public 
使用class 定义类 默认的类型是private

Friends
类中声明一些方程或类为friend，就可以访问到非public的成员了

### 7.3 Additional class Features

返回*this
成员函数修改对象记得返回对象的引用
针对const对象，成员函数可以重载出一个const 函数

Class Types

a class can have data members that are pointers or references to its own type
因为指针 引用可以指向仅仅声明还未定义的class

朋友的朋友不是朋友
声明类 或者方程为朋友
`friend class Window_mgr;`
`friend void Window_mgr::clear(ScreenIndex);`

### 7.4 Class Scope

类的定义过程分以下两个规则：
1. First, the member declarations are compiled.
1. Function bodies are compiled only after the entire class has been seen.

注意以上规则仅限函数体内，函数的返回值 参数列表需要已经定义

if a member uses a name from an outer scope and that name is a type, then the class may not
subsequently redefine that name

成员函数参数不要与成员名字重复

：：height 表示全局变量

### 7.5 Constructor Revisited
初始化与赋值是不同的概念：静态变量的初始化是在编译时进行，变量的赋值是在函数或程序运行时进行。静态变量只初始化一次，但可以通过赋值的方式多次修改静态变量的值。

// ok: explicitly initialize reference and const members
ConstRef::ConstRef(int ii): i(ii), ci(ii), ri(i) { }

Delegating Constructors 授权构造器

### 7.6 static Class Members

使用static 声明一个成员与class有关，而不是与具体的对象有关
static 没有this 指针 this 只能访问非static对象

static 元素的访问方式
double r;

r = Account::rate(); // access a static member using the scope operator

Even though static members are not part of the objects of its class, we can use an
object, reference, or pointer of the class type to access a static member:
Account ac1;
Account *ac2 = &ac1;
// equivalent ways to call the static member rate function
r = ac1.rate(); // through an Account object or reference
r = ac2->rate(); // through a pointer to an Account object
Member functions can use static members directly, without the scope operator

As one example, a static data member can have incomplete type (§ 7.3.3, p. 278). In
particular, a static data member can have the same type as the class type of which
it is a member. A nonstatic data member is restricted to being declared as a pointer
or a reference to an object of its class
> class Bar {
> public:
> // ...
> private:
> static Bar mem1; // ok: static member can have incomplete type
> Bar *mem2; // ok: pointer member can have incomplete type
> Bar mem3; // error: data members must have complete type
> 
> };

Another difference between static and ordinary members is that we can use a
static member as a default argument

> class Screen {
> public:
> // bkground refers to the static member
> // declared later in the class definition
> Screen& clear(char = bkground);
> private:
> static const char bkground;
> };
> A nonstatic data member may not be used as a default argument because its value
> is part of the object of which it is a member. Using a nonstatic data member as a
> default argument provides no object from which to obtain the member’s value and so
> is an error

在C++中，mutable也是为了突破const的限制而设置的。被mutable修饰的变量，将永远处于可变的状态，即使在一个const函数中。

 如果一个成员函数的不会修改数据成员，那么最好将其声明为const，因为const成员函数中不允许对数据成员进行修改，如果修改，编译器将报错，这大 大提高了程序的健壮性