Global objects are allocated at program start-up and destroyed when the program ends.

Local, automatic objects are created and destroyed when the block in which they are defined is entered and exited. 

Local static objects are allocated before their first use and are destroyed when the program ends.

Static memory 
is used for local static objects (§ 6.1.1, p. 205), for class static data members and for variables defined outside any function

Stack memory is used for nonstatic objects defined inside functions.

Objects allocated in static or stack memory are automatically created and destroyed by the compiler. Stack objects exist only while the block in which they are defined is executing; static objects are allocated before they are used, and they are destroyed when the program ends.

The program controls the lifetime of dynamic objects; our code must explicitly destroy such objects when they are no longer needed.

### 12.1. Dynamic Memory and Smart Pointers
A smart pointer acts like a regular pointer with the important exception that it automatically deletes the object to which it points.

shared_ptr, which allows multiple pointers to refer to the same object

unique_ptr, which “owns” the object to which it points.

weak_ptr that is a weak reference to an object managed by a shared_ptr

**12.1.1. The shared_ptr Class**

shared_ptr<list<int>> p2; // shared_ptr that can point at a list of ints

A default initialized smart pointer holds a null pointer

shared_ptr指针类的方法：
make_shared()   The safest way to allocate and use dynamic memory

Copying and Assigning shared_ptrs

When we copy or assign a shared_ptr, each shared_ptr keeps track of how many other shared_ptrs point to the same object

the counter associated with a shared_ptr is incremented when：
* we use it as the right-hand operand of an assignment
* we pass it to function by value
* return it from a function by value

The counter is decremented when：
* we assign a new value to the shared_ptr
* the shared_ptr itself is destroyed, such as when a local shared_ptr goes out of scope

Once a shared_ptr’s counter goes to zero, the shared_ptr automatically frees the object that it manages

If you put shared_ptrs in a container, and you subsequently need to use some, but not all, of the elements, remember to erase the elements you no longer need

Programs tend to use dynamic memory for one of three purposes:
* They don’t know how many objects they’ll need
* They don’t know the precise type of the objects they need
* They want to share data between several objects

each vector “owns” its own elements. When we copy a vector, the elements in the original vector and in the copy are separate from one another

**The elements allocated by a vector** exist only while the vector itself exists. When a vector is destroyed, the elements in the vector are also destroyed.

**12.1.2. Managing Memory Directly**

dangling pointer:When we delete a pointer, that pointer becomes invalid. Although the pointer is invalid, on many machines the pointer continues to hold the address of the (freed) dynamic memory.

we cannot implicitly convert a built-in pointer to a smart pointer

shared_ptr<int> p1 = new int(1024); // error: must use direct initialization

shared_ptr<int> p2(new int(1024)); // ok: uses direct initialization

never use get to initialize or assign to another smart pointer

shared_ptr<connection> p(&c, end_connection);

cautions:
* Don’t use the same built-in pointer value to initialize (or reset) more than one smart pointer.
* Don’t delete the pointer returned from get().
* Don’t use get() to initialize or reset another smart pointer
* If you use a pointer returned by get(), remember that the pointer will become invalid when the last corresponding smart pointer goes away.
* If you use a smart pointer to manage a resource other than memory allocated by new, remember to pass a deleter

**12.1.5. unique_ptr**
Because a unique_ptr owns the object to which it points, unique_ptr does not support ordinary copy or assignment
we can transfer ownership from one (nonconst) unique_ptr to another by calling release or reset

`unique_ptr<string> p2(p1.release()); // release makes p1 null`
`unique_ptr<string> p3(new string("Trex"));`
`// transfers ownership from p3 to p2`
`p2.reset(p3.release()); // reset deletes the memory to which p2 had pointed`

We can copy or assign a unique_ptr that is about to be destroyed. The most common example is when we return a unique_ptr from a function

A unique_ptr “owns” the object to which it points. Unlike shared_ptr, only one unique_ptr at a time can point to a given object.

**12.1.6. weak_ptr**

A weak_ptr (Table 12.5) is a smart pointer that does not control the lifetime of the object to which it points. Instead, a weak_ptr points to an object that is managed by a shared_ptr. Binding a weak_ptr to a shared_ptr does not change the reference count of that shared_ptr.

weak_ptr:we can prevent the user from attempting to access a vector that no longer exists

### 12.2. Dynamic Arrays
It is important to remember that what we call a dynamic array does not have an array type.

objects allocated by new—whether allocated as a single object or in an array—are default initialized.

* int *pia = new int[10]; // block of ten uninitialized ints
* int *pia2 = new int[10](); // block of ten ints value initialized to 0
* string *psa = new string[10]; // block of ten empty strings
* string *psa2 = new string[10](); // block of ten empty strings

char *cp = new char[0];

This pointer acts as the off-the-end pointer

**Freeing Dynamic Arrays**
delete p; // p must point to a dynamically allocated object or be null

delete [] pa; // pa must point to a dynamically allocated array or be null

**Smart Pointers and Dynamic Arrays**

unique_ptr<int[]> up(new int[10]);

up.release(); // automatically uses delete[] to destroy its pointer

Unlike unique_ptr, shared_ptrs provide no direct support for managing a dynamic array. If we want to use a shared_ptr to manage a dynamic array, we must provide our own deleter

// to use a shared_ptr we must supply a deleter
shared_ptr<int> sp(new int[10], [](int *p) { delete[] p; });
sp.reset(); // uses the lambda we supplied that uses delete[] to free the array

// shared_ptrs don't have subscript operator and don't support pointer arithmetic
`for (size_t i = 0; i != 10; ++i)`
`*(sp.get() + i) = i; // use get to get a built-in pointer`
There is no subscript operator for shared_ptrs, and the smart pointer types do not support pointer arithmetic. As a result, to access the elements in the array, we must use get to obtain a built-in pointer, which we can then use in normal ways.

