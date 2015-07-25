### 9.2. Container Library Overview
构造器
* C c 
* C c1(c2) C c1=c2 对于array必须是相同的大小
* C c(b,e)   not valid for array
* C c={a}    valid for array
* C c{a,b,c....}

赋值与交换
* c1=c2
* c1={a,b,c...} not valid for array
* a.swap(b)
* swap(a,b) 比copy要快
* assign seq.assign(n,t) not valid for array and associative containers

等于与关系符号
* == ！= 所有的容器都适用
* < <= > >= 关系 对于无序的关联容器无效 比如list forward_list


list forward_list 为链表，可以在常数时间内实现插入删除

在初始化赋值时，如果是直接copy 容器类型与成员类型必须一致，使用iterators时，可以转化的类型也可以

* vector<int> ivec(10, -1); // ten int elements, each initialized to -1
* list<string> svec(10, "hi!"); // ten strings; each element is "hi!"
* forward_list<int> ivec(10); // ten elements, each initialized to 0
* deque<string> svec(10); // ten elements, each an empty string

array 不可以这样初始化

* associative containers关联容器：关联容器通过键(key)存储和读取元素
* sequential containers顺序容器：通过元素在容器中的位置顺序存储和访问元素

定义array必须声明array的成员类型 容器大小

**It is worth noting that although we cannot copy or assign objects of built-in array**
**types , there is no such restriction on array**

containers:size() empty() max_size()

容器的判断 必须是相同的类型，不能是无序的关系容器

### 9.3. Sequential Container Operations
**When we use an object to initialize a container, or insert an object into a container, a copy of that object’s value is placed in the container, not the object itself.**

list, forward_list, and deque 支持push_front vector不支持

insert 可以在任意位置插入 slist.insert(iter, "Hello!");

**Each sequential container, including array, has a front member, and all except forward_list also have a back member. These operations return a reference to the first and last element**

string, vector, deque, and array also provide the subscript operator

使用at 更安全 会抛出一个out_of_range exception

erase 可以删除iterator指向的元素

forward_list 的方法 insert_after emplace_after erase_after

resize 改变容器大小

容器添加删除操作可能会使iterator失效 失效的意思是不指向任何一个元素

1. iter = vi.insert(iter, *iter); // duplicate the current element 
iter += 2; // advance past this element and the one inserted before it

1. iter = vi.erase(iter); // remove even elements // don't advance the iterator; iter denotes the element after the one we erased

在循环访问并改变容器中，一定要记得修改iterator


Ordinarily when we create a string from a const char*, the array to which the  pointer points must be null terminated;

characters are copied up to the null. If we also  pass a count, the array does not have to be null terminated. If we do not pass a count and there is no null, or if the given count is greater than the size of the array, the operation is undefined.

* const char *cp = "Hello World!!!"; // null-terminated array
* char noNull[] = {'H', 'i'}; // not null terminated
* string s1(cp); // copy up to the null in cp; s1 == "Hello World!!!"
* string s2(noNull,2); // copy two characters from no_null; s2 == "Hi"
* string s3(noNull); // undefined: noNull not null terminated
* string s4(cp + 6, 5);// copy 5 characters starting at cp[6]; s4 == "World"
* string s5(s1, 6, 5); // copy 5 characters starting at s1[6]; s5 == "World"
* string s6(s1, 6); // copy from s1 [6] to end of s1; s6 == "World!!!"
* string s7(s1,6,20); // ok, copies only to end of s1; s7 == "World!!!"
* string s8(s1, 16); // throws an out_of_range exception

substr
* string s("hello world");
* string s2 = s.substr(0, 5); // s2 = hello
* string s3 = s.substr(6); // s3 = world
* string s4 = s.substr(6, 11); // s3 = world
* string s5 = s.substr(12); // throws an out_of_range exception

find

**The string search functions return string::size_type, which is an unsigned type. As a result, it is a bad idea to use an int, or other signed type, to hold the return from these functions**

The find function does the simplest search. It looks for its argument and returns the index of the first match that is found, or npos if there is no match

### 9.6. Container Adaptors
stack queue  deque
priority_queue vector

