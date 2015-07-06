### 3.1 Namespace using Declarations
使用库中的名字 则需要添加 名字空间 std
using declaration 让我们可以方便的使用namespace 中的名字，不用加namespace_name:: 前缀
头文件中的代码不能使用 using 声明，否则每个调用该头文件的程序得到同样的using 声明，本地的名字与声明的名字可能发生名字冲突
`using std::cin;
using std::cout;
using std::endl;`
### 3.2 Library string Type
初始化 
string s1; // default initialization; s1 is the empty string 里面有一个元素'\0'
string s2 = s1; // s2 is a copy of s1
string s2(s1); 上同
string s3 = "hiya"; // s3 is a copy of the string literal
string s4(10, 'c'); // s4 is cccccccccc
使用= 为拷贝初始化 省略= 为直接初始化
拷贝初始化 也适用多值初始化

`string s8 = string(10, 'c'); // copy initialization; s8 is cccccccccc`

先生成一个string 对象 再copy给 s8
string 支持的操作
cin>> // read a whitespace-separated string into s
cout<< // write s to the output
getline 存储一行 可以存储空格
.empty() return bool
.size() return the length of a string(the number of characters)
size()返回的类型为 size_type 是string的同伴类型，无符号
所以 s.size()<n 始终为true 如果n为负 因为在比较的时候，n会转化为unsign类型，负数变成很大的正数。
避免在size()的表达式中使用int
comparing strings
> 1. If two strings have different lengths and if every character in the shorter
> string is equal to the corresponding character of the longer string, then the
> shorter string is less than the longer one.
> 2. If any characters at corresponding positions in the two strings differ, then
> the result of the string comparison is the result of comparing the first
> character at which the strings differ.

赋值for string
string st1(10, 'c'), st2; // st1 is cccccccccc; st2 is an empty string
st1 = st2; // assignment: replace contents of st1 with a copy of st2
// both st1 and st2 are now the empty string

加 string
string s1 = "hello, ", s2 = "world\n";
string s3 = s1 + s2; // s3 is hello, world\n
s1 += s2; // equivalent to s1 = s1 + s2
string 与常量相加
必须要有至少一个string 操作数
string s4 = s1 + ", "; // ok: adding a string and a literal
string s5 = "hello" + ", "; // error: no string operand
string s6 = s1 + ", " + "world"; // ok: each + has a string operand
string s7 = "hello" + ", " + s2; // error: can't add string literals

处理string中的字符
range for表达式
for(declaration : expression)
     statement
例子：
string str("some string");
// print the characters in str one character to a line
for (auto c : str) // for every char in str
   cout << c << endl; // print the current character followed by a newline

string s("Hello World!!!");
// convert s to uppercase
for (auto &c : s) // for every char in s (**note: c is a reference**)
   c = toupper(c); // c is a reference, so the assignment changes the char
in s
cout << s << endl;

### 3.3 Libary vector Type
A vector is a collection of objects, all of which have the same type.
vector 是类模板 class template 本身不是函数或类
但是可以实例化为类 或函数 用<> 来提供实例化信息
除了引用之外都可以实例化 vector 模板
It is worth noting..值得注意的是

定义初始化 vector
vector<int> ivec; // initially empty
// give ivec some values
vector<int> ivec2(ivec); // copy elements of ivec into ivec2
vector<int> ivec3 = ivec; // copy elements of ivec into ivec3
vector<string> svec(ivec2); // error: svec holds strings, not ints

列初始化 （在新标准下）
vector<string> articles = {"a", "an", "the"};
复制初始化（如=）只能单个初始化
类内初始化中，我们必须使用复制初始化或者圆括号初始化
列初始化千万不要使用圆括号
列初始化中如果花括号中的元素不能初始化，则将被用以构造对象
vector<string> v8{10, "hi"};// v8 has ten elements with value "hi"
vector<string> v7{10}; // v7 has ten default-initialized elements
vector 操作
adding elements to a vector
push_back()
vector 循环添加元素 不要使用for
empty() size() v[n] v1=v2 v1={a,b,c} == !=
下标操作subscript 只能操作已经存在的元素
###3.4 Introducing Iterators
like pointers,iterators give us indirect access to an object
as with 正如
我们并不是很清楚iterator的类型，故使用auto

`auto b = v.begin(), e = v.end();`

如果容器为空，则begin 与end 返回值 相同
iterator支持的操作
*iter 返回对应元素的引用
iter->mem 返回元素中定义的方法或名字
++ -- 移动
== ！= 判断是否位置相同
end()并不指向具体的元素，不能被解析

只有少数的类型支持 下标操作，< >操作
但大多数都支持游标iterator == ！=
我们也可定义iterator

> vector<int>::iterator it; // it can read and write vector<int> elements
> string::iterator it2; // it2 can read and write characters in a string
> vector<int>::const_iterator it3; // it3 can read but not write elements
> string::const_iterator it4; // it4 can read but not write
> characters

如果vector是const 则 begin end 返回const iterator
cbegin cend 指定返回const iterator

(*it).empty() yes *it.empty() no 单目运算符从右向左
-> 包含了deference 与 member access 两个操作 it->empty()
改变容器大小的操作可能会使iterator失效，所以循环中使用iterator 就不要添加元素到容器中
两个iterator 可以做-运算，返回值为sign 
why did we write mid = beg + (end - beg) / 2; instead of mid = (beg + end)/2;?
因为iterator 相加可能会出现溢出问题
### 3.5. Arrays 
array 与 vector 不同，它的大小是固定的 运行效率更高但是lose flexibility
定义大小可以使用表达式
int ia[4 * 7 - 14]; yes
array是built-in type 函数内定义则 未定义内容

**不能使用复制copy初始化 也不能互相赋值**

int *ptrs[10]; // ptrs is an array of ten pointers to int
int &refs[10] = /* ? */; // error: no arrays of references
int (*Parray)[10] = &arr; // Parray points to an array of ten ints
int (&arrRef)[10] = arr; // arrRef refers to an array of ten ints

在绝大多数的表达式中，我们使用数组对象，实际是在使用指向数组第一个元素的指针
除了decltype（） 表达式，返回的依然是array类型
arry 还可以使用 begin end 返回位置指针
int ia[]={0,1,2,3,4,5,6};
int* beg=begin(ia); pointer to the first element in ia
int* last=end(ia); pointer one past the last element in ia

我们可以使用subscript操作 到任何指针上，只要这个指针指向数组中的元素
与库类型的vector string的重要不同在于 array的subscript可以是负值

C-style string null结束的字符数组，字符串常量是C-style strings 尽量避免使用C-style strings
C-style string 不能使用< > == 来进行字符串比较，必须使用函数 strcmp
其他的诸如+ 操作类似 library string要比C-style string 方便安全

C-style string 与 string的融合规则
> we can use a null-terminated character array anywhere that we can
> use a string literal:
> • We can use a null-terminated character array to initialize or assign a string.
> • We can use a null-terminated character array as one operand (but not both
> operands) to the string addition operator or as the right-hand operand in the
> string compound assignment (+=) operator.

例子：
char *str = s; // error: can't initialize a char* from a string
const char *str = s.c_str(); // ok 可以使用c_str 转化

我们可以使用array 去初始化一个vector 反之不可
int int_arr[] = {0, 1, 2, 3, 4, 5};
// ivec has six elements; each is a copy of the corresponding element in int_arr
vector<int> ivec(begin(int_arr), end(int_arr));

### 3.6 multidimensional Arrays
遍历多维数组
int ia[][];
for (auto &row : ia) // for every element in the outer array
   for (auto &col : row) { // for every element in the inner array
        col = cnt; // give this element the next value
        ++cnt; // increment cnt
}
为了避免数组 与指针的转化，我们使用引用，内层循环必须使用引用
可以使用 using 给类型起别名
using int_array = int[4]; // new style type alias declaration;
68)
typedef int int_array[4]; // equivalent typedef declaration; 
// print the value of each element in ia, with each inner array on its own line
for (int_array *p = ia; p != ia + 3; ++p) {
     for (int *q = *p; q != *p + 4; ++q)
              cout << *q << ' ';
      cout << endl;
}
