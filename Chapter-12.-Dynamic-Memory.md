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




