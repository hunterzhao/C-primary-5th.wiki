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




