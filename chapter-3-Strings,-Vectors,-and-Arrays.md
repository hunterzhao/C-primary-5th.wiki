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