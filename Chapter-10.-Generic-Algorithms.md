These algorithms are generic:They operate on different types of containers and on elements of various types.
### 10.1. Overview
find 可以操作各种容器，包括array
> int ia[] = {27, 210, 12, 47, 109, 83};
> int val = 83;
> int* result = find(begin(ia), end(ia), val);
Here we use the library begin and end functions (§ 3.5.3, p. 118) to pass a pointer to the first and one past the last elements in ia.

**Algorithms Never Execute Container Operations**

* Algorithms never change the sizeof the underlying container. 
* Algorithms may change the values of the elements stored in the container, and they may move elements around within the container. 
* They do not, however, ever add or remove elements directly.

### 10.2. A First Look at the Algorithms
指针的操作使得算法可以脱离容器本身，只要元素本身是可操作的。
常见算法
find(begin，end,val);
count(begin,end,val);
accumulate(begin,end,ini_val);(The type of the third argument to accumulate determines which addition
operator is used and is the type that accumulate returns.)

// error: no + on const char*
* string sum = accumulate(v.cbegin(), v.cend(), "");
* string sum = accumulate(v.cbegin(), v.cend(), string(""));

// roster2 should have at least as many elements as roster1
equal(roster1.cbegin(), roster1.cend(), roster2.cbegin());
char* string 支持== > < 不支持赋值 复制
char[] string 支持> < 不支持==判断字符串是否相同

fill(begin,end,val) assign the val to the elements

fill_n(begin,n,val)

auto it = back_inserter(vec); // assigning through it adds elements to vec

fill_n(back_inserter(vec), 10, 0); // appends ten elements to vec

auto ret = copy(begin(a1), end(a1), a2); // copy a1 into a2

ret will point just past the last element copied into a2

replace(ilst.begin(), ilst.end(), 0, 42);

replace_copy(ilst.cbegin(), ilst.cend(), back_inserter(ivec), 0, 42);

sort()
auto end_unique=unique(begin,end);

erase(end_unique,end());

### 10.3. Customizing Operations 定制操作
Predicates
// resort by length, maintaining alphabetical order among words of the same length
stable_sort(words.begin(), words.end(), isShorter);

**Lambda expressions**
Unlike a function, lambdas may be defined inside a function. A lamba expression has the form

[capture list] (parameter list) -> return type { function body }

capture list is an (often empty) list of local variables defined in the enclosing function

unlike ordinary functions, a lambda must use a trailing return to specify its return type.

// print words of the given size or longer, each one followed by a space
`for_each(wc, words.end(), [](const string &s){cout << s << " ";});`

如果lamdba 不是单return 则默认返回void，如果只有一个return则可以自动识别返回类型

###10.4. Revisiting Iterators
insert iterator
* back_inserter (§ 10.2.2, p. 382) creates an iterator that uses push_back.
* front_inserter creates an iterator that uses push_front.
* inserter creates an iterator that uses insert.
直接将要插入的值付给iterator即可

stream iterator
istream_iterator  

`istream_iterator<int> in_iter(cin), eof; // read ints from cin
vector<int> vec(in_iter, eof); // construct vec from an iterator range`

ostream_iterator

`ostream_iterator<int> p(cout);
copy(vec.begin(), vec.end(), out_iter); 
cout << endl;`

reverse iterator
stream iterator，forward_list没有，只有支持++ --的容器才能有reverse iterator
vec.rbegin(); vec.rend() 返回reverse iterator
**That iterator is a reverse iterator, which means that it goes backward toward the beginning of the string**
 base() 将reverse_itor 转化为普通iterator 并且位置+1
move iterator

### 10.5. Structure of Generic Algorithms （结构通用算法）
Input iterators：
* Equality and inequality operators (==, !=) to compare two iterators
* Prefix and postfix increment (++) to advance the iterator
* Dereference operator (*) to read an element; dereference may appear only on the right-hand side of an assignment
* The arrow operator (->) as a synonym for (* it).member—that is, dereference the iterator and fetch a member from the underlying object

The find and accumulate algorithms require input iterators; istream_iterators are input iterators.

Output iterators:
* Prefix and postfix increment (++) to advance the iterator
* Dereference (*), which may appear only as the left-hand side of an assignment
* (Assigning to a dereferenced output iterator writes to the underlying element.)

copy is an output iterator. The ostream_iterator type is an output iterator.

Forward iterators:
* can read and write a given sequence. 
* They move in only one direction through the sequence. 
* Forward iterators support all the operations of both input iterators and output iterators

The replace algorithm requires a forward iterator; iterators on forward_list are forward iterators.

Bidirectional iterators:
* can read and write a sequence forward or backward. 
* In addition to supporting all the operations of a forward iterator.
* a bidirectional iterator also supports the prefix and postfix decrement (--) operators.

The reverse algorithm requires bidirectional iterators, and aside from forward_list, the library containers supply iterators that meet the requirements for a bidirectional iterator.

Random-access iterators:
*  The relational operators (<, <=, >, and >=) to compare the relative positions of two iterators.
*  Addition and subtraction operators (+, +=, -, and -=) on an iterator and an integral value. The result is the iterator advanced (or retreated) the integral number of elements within the sequence.
*  The subtraction operator (-) when applied to two iterators, which yields the distance between two iterators.
*  The subscript operator (iter[n]) as a synonym for * (iter + n).

The sort algorithms require random-access iterators. 
Iterators for array, deque,string, and vector are random-access iterators, as are pointers when used to
access elements of a built-in array

**Some Algorithms Use Overloading to Pass a Predicate（谓语）**

**Algorithms with _if Versions**

find(beg, end, val); // find the first instance of val in the input range

find_if(beg, end, pred); // find the first instance for which pred is true

**Distinguishing Versions That Copy from Those That Do Not**

reverse(beg, end); // reverse the elements in the input range

reverse_copy(beg, end, dest);// copy elements in reverse order into dest

### 10.6. Container-Specific Algorithms
Unlike the other containers, list and forward_list define several algorithms as members.

In particular, the list types define their own versions of sort, merge,remove, reverse, and unique.

a crucially important difference between the list-specific and the generic versions is that the list versions change the underlying container.


### SUMMARY
Algorithms never directly change the size of the sequences on which they operate.They may copy elements from one position to another but cannot directly add or remove elements.

Although algorithms cannot add elements to a sequence, an insert iterator may doso. An insert iterator is bound to a container. When we assign a value of the container’s element type to an insert iterator, the iterator adds the given element to the container.



