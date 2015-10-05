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

