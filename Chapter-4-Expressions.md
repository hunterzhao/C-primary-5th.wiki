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
前缀++ 的优先级precendence高于 取地址符* *p++ 与*(p++)相同
大部分的运算符不保证哪个操作数先被计算。当一个表达式同时使用两次一个变量时这个问题就关键了。
所以建议分开写

### 4.6 the Member Access Operators
. 与 ->
. 从对象的类获取成员
-> 与 (*ptr).mem 一致
string 不支持++  单目运算符从右到左
### 4.7 the conditional Operator
### 4.8 the Bitwise Operators
强烈建议左移位操作只用于 无符号数

& | ^

### 4.9 the sizeof operator
两种形式
1.sizeof (type)
2.sizeof expr
The sizeof operator is unusual in that it does not evaluate its operand
sizeof *p =sizeof(*p) 不会判断p是否有效，直接返回类型大小
sizeof f()
 1）不可以对返回值类型为空的函数求值。 
 2）不可以对函数名求值。
 3）对有参数的函数，在用sizeof时，须写上实参表。

## 4.11 Type Conversions
隐式转换 implicit conversions 规则
1.types smaller than int first promoted to larger integral type
2.in conditional nonbool convert to bool
3.in initialization,initializer convert to the type of variable
4.arithmetic and relational expressions with operand of mix types,the types are converted to a common type

算数转换 arithmentic conversions
bool, char, signed char, unsigned char, short ,unsigned short ,int, unsigned int, long, unsigned long, long long, or unsigned long long

unsigned int 与 long unsigned short 与 int如何转换 要看两者的大小了
其他隐式转换
array to pointer
pointer conversion
0 nullpter can be converted to any pointer type
a pointer to any nonconst type can be converted to void* 
bool conversion
conversion to const 
We can convert a pointer to a nonconst type to a pointer to the corresponding const type, and similarly for references
Conversions Defined by Class Types
string s, t = "a value"; // character string literal converted to type string
显示转化 explicit conversions
static_cast
double slope = static_cast<double>(j) / i;
useful when a larger arithmetic type is assigned to a smaller type
void * 指针不能隐式转化为其他类型指针，可以通过static_cast 显示转化

`double *dp = static_cast<double*>(p);`

如果转化回来的指针类型不匹配，则结果是未定义的
const_cast（有点用处）
A const_cast changes only a low-level const in its operand
只有 const_cast 可以用来也只能用来修改 const对象的const性质
### 4.12 运算符优先度

**Most operators do not specify the order in which operands are evaluated**

