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

