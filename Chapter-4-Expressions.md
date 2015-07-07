### 4.1 Fundamentals 基本面
unary and binary operators 一元与二元操作符
ternary 三元
主要知识点 运算符的优先级precedence 运算转化Conversions 运算符重载Overloaded
左值lvalue 右值rvalue 
> we can use an lvalue when an rvalue is required,
> but we cannot use an rvalue when an lvalue (i.e., a location) is required. When we
> use an lvalue in place of an rvalue, the object’s contents (its value) are used.

优先级与结合律
处理混合运算的建议
1.困惑时，请加括号
2.在操作数改变时，不要再在同一个表达式中再次使用它

### 4.2 Arithmetic Operators
bool b = true;
bool b2 = -b; // b2 is true!
remainder 余数
(-m)/n and m/(-n) are always equal to -(m/n)
m%(-n) is equal to m%n, and (-m)%n is equal to -(m%n) 取余的符号只与分子符号有关

### 4.3 逻辑 关系运算符
逻辑关系运算符都是从左到右
bool 值只用于判断不要用于算数运算

### 4.4 Assignment operators
=的左边必须是可以修改的左值
赋值操作是在两个已经存在的对象间进行的，而初始化是要创建一个新的对象，并且其初值来源于另一个已存在的对象
编译器会区别这两种情况，赋值的时候调用重载的赋值运算符，初始化的时候调用拷贝构造函数。如果类中没有拷贝构造函数，则编译器会提供一个默认的。这个默认的拷贝构造函数只是简单地复制类中的每个成员
在新标准下，我们可以使用列表初始化 {}
列表初始化不支持narrowing conversion
 = 从右向左 底优先度
例子：
int i;
// a better way to write our loop---what the condition does is now clearer
while ((i = get_value()) != 42) {
// do something ...
}
### 4.5 Increment and Decrement Operators

