Associative and sequential containers differ from one another in a fundamental way:

1.Elements in an associative container are stored and retrieved by a key. 

2.elements in a sequential container are stored and accessed sequentially by their position in the container.

### 11.1. Using an Associative Container

### 11.2. Overview of the Associative Containers
The associative containers do not support the sequential-container position-specific operations, such as push_front or back.

the associative containers do not support the constructors or insert operations that take an element value and a count.

定义一个关联容器

map<string, size_t> word_count; // empty
// list initialization

set<string> exclude = {"the", "but", "and", "or", "an", "a", "The", "But", "And", "Or", "An","A"};
// three elements; authors maps last name to first

map<string, string> authors = { {"Joyce", "James"},{"Austen", "Jane"},{"Dickens", "Charles"} };

The keys in a map or a set must be unique; there can be only one element with a given key. The multimap and multiset containers have no such restriction;

初始化
`set<int> iset(ivec.cbegin(), ivec.cend());`
`multiset<int> miset(ivec.cbegin(), ivec.cend());`

 bool fncomp (int lhs, int rhs) {return lhs<rhs;} //定义一个函数,函数名是普通变量，不是指针
 bool(*fn_pt)(int,int) = fncomp;   //定义一个函数指针，将fncomp赋给该指针

 std::multiset<int,bool(*)(int,int)> sixth (fn_pt); // function pointer as Compare

也可以使用decltype函数获取指针类型

 std::multiset<int,decltype(fn_pt)*> sixth (fn_pt);

定义一个容器multiset， 顺序是左边值小于右边值

The pair Type

left,right

pair<T1,T2> p(v1,v2);
pair<T1,T2> p={v1,v2};

both the iterator and const_iterator types, both types of iterators give us read-only access to the elements in the set.

we do not use the generic algorithms (Chapter 10) with the associative containers.

map中的属性

key_type	The first template parameter (Key)	
mapped_type	The second template parameter (T)	
value_type	pair<const key_type,mapped_type>

map 的insert 返回pair 第一个为指针，第二个为bool，是否已经在map中，已经在返回false

Subscripting a map

Unlike vector or string, the type returned by the map subscript operator differs from the type obtained by dereferencing a map iterator.

### 11.4. The Unordered Containers

containers use a hash function and the key type’s == operator.

An unordered container is most useful when we have a key type for which there is no obvious ordering relationship among the elements. These containers are also useful for applications in which the cost of
maintaining the elements in order is prohibitive.

They also use an object of type hash<key_type> to generate the hash code for each element

the unordered containers use the == operator on the key type to compare elements.