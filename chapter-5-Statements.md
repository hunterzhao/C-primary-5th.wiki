### 5.1simple Statements
### 5.2Statement Scope
### 5.3Conditional statements
switch 的case 后面必须是integral const 表达式 不要忘记break

the language does not allow us to jump over an initialization if the initialized variable is in scope at the point to which control transfers.
如果我们需要定义与初始化一个变量在case中，可以将其定义在{block }中
这样就可以保证在后面的变量在scope 外
case true:
{
// ok: declaration statement within a statement block
string file_name = get_file_name();
// ...
}
break;
case false:
if (file_name.empty()) // error: file_name is not in scope
### 5.4 Iterative Statements
Range for
for (declaration : expression)
     statement

do while 不允许条件中定义变量
### 5.5Jump Statement
break continue goto return
A break affects only the nearest enclosing loop or switch
A continue can appear only inside a for, while, or do while loop

### 5.6 try Blocks and Exception Handling
variables declared inside a try block are inaccessible outside the block in particular, they are not accessible to the catch clauses.




