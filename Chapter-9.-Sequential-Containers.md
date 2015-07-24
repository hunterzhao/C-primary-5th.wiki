### 9.2. Container Library Overview
构造器
* C c 
* C c1(c2) C c1=c2 对于array必须是相同的大小
* C c(b,e)   not valid for array
* C c{a,b,c....}

赋值与交换
* c1=c2
* c1={a,b,c...} not valid for array
* a.swap(b)
* swap(a,b)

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

