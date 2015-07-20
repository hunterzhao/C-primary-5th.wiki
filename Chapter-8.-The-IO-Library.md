已经使用的IO 库
* istream (input stream) type, which provides input operations
* ostream (output stream) type, which provides output operations
* cin, an istream object that reads the standard input
* cout, an ostream object that writes to the standard output
* cerr, an ostream object, typically used for program error messages, that writes to the standard error
* The >> operator, which is used to read input from an istream object
* The << operator, which is used to write output to an ostream object
* The getline function (§ 3.2.2, p. 87), which reads a line of input from a given istream into a given string

我们不能够拷贝或者赋值 IO类型的对象
所以我们也不能使用IO对象传参 返回 只能使用引用 而且引用不能是const类型

strm.iostate类型 可以提供stream的状态信息
strm.iostate 的值有 strm.badbit strm.failbit strm.eofbit strm.goodbit
方法：s.eof() s.fail() s.bad() s.good() s.clear() rest condition in stream to valid state
s.clear(flags) s.setstate(flags) s.rdstate()

最简单的判断stream 对象状态的方法是使用对象作为判读条件

// turns off failbit and badbit but all other bits unchanged
cin.clear(cin.rdstate() & ~cin.failbit & ~cin.badbit);


输出缓冲区管理

缓冲区被清空的情况：

当程序完成了，main 的 return 的一部分工作就是清除输出缓冲区

缓冲区满了，会清除缓冲区内容

使用诸如endl 的操作符 主动清除 缓冲区内容

使用 unitbuf 操作符操作符 设置流内部状态为empty 默认情况下 unibuf设置为cerr，所以写进cerr会被马上清空缓冲区

一个 输出 stream 跟着另一个 流也会清除

* cout << "hi!" << endl; // writes hi and a newline, then flushes the buffer
* cout << "hi!" << flush; // writes hi, then flushes the buffer; adds no data
* cout << "hi!" << ends; // writes hi and a null, then flushes the buffer

unitbuf 操作符 放在中间的cout不同

cout << unitbuf; // all writes will be flushed immediately
// any output is flushed immediately, no buffering
cout << nounitbuf; // returns to normal buffering

### 8.2. File Input and Output
ifstream read from a given file
ofstream write to a given file
fstream reads and writes a given file

* ifstream in(ifile); // construct an ifstreamand open the given file
* ofstream out; // output file stream that is not associated with any file
* out.open(ifile + ".copy"); // open the specified file

**When an fstream object is destroyed, close is called automatically.**

文件模式

* in open for input （may be set only for an ifstream or fstream object.）
* out open for output （may be set only for an ofstream or fstream object.）
* app seek to the end before every write 
* ate seek to the end immediately after the open
* trunc truncate the file （may be set only when out is also specified.）
* binary Do IO operations in binary mode

默认下 打开ofstream 文件的内容会被清空，唯一的防治ostream清空文件的方法是使用app

Any time open is called, the file mode is set, either explicitly or implicitly. Whenever a mode is not specified, the default value is used.

An **istringstream** is often used when we have some work to do on an entire line, and other work to do with individual words within a line.

