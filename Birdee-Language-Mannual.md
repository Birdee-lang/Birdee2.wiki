# Birdee Language Mannual

Birdee is a static programming language and it adopts part of the syntax from Visual Basic. Birdee allows top-level code, so you don't need to write a "main" function and any code in the top-level will be executed as the main funtion.

## 1. Hello world!

Our first Birdee program prints a line of words "Hello world" on the console. Create a file named "hello.bdm", and write a simple line of code in the file:

```vb
println("Hello world")
```

Then compile it with command:

```shell
birdeec -i hello.bdm -o hello.o -e
gcc -o hello hello.o birdee.o libBirdeeRuntime.a -lgc
```
 
More command line options for "birdeec" can be found [here](https://github.com/Menooker/Birdee2/wiki/Compiler-command-line-mannual).

Now we have our first Birdee program compiled in file "hello". Run it by:

```shell
./hello
```

## 2. Language Basics

In this section, the basic syntax the Birdee will be explained to build more complex programs.

## 2.1 Variables and expressions

Variables are holders for data. They have types specified when they are defined. There are basic types in Birdee, which include boolean (true/false), byte (8-bit signed integer), int (32-bit signed integer), long (64-bit signed integer), uint (32-bit unsigned integer), ulong (64-bit unsigned integer), float (32-bit float-point number), double (64-bit float-point number) and pointer (native pointer type). Complex types like array and class will be explained later. (Note: the class type "string" is one of the most commonly used class in Birdee, and we have already used it in our "hello world" example!)

### 2.1.1 Variables definitions 

To define a variable, use the keyword "dim". The basic syntax is shown below. The variable\_name can be any valid name composed by "\_", numbers (0-9) and English characters (a-z and A-Z). In addition, the variable\_name should not be one of the keywords of Birdee, such as "dim" and "as". The type can be a basic type, array type or class type.

```vb
dim {variable_name} as {type}
```

Below is an example to define a variable named "v" with integer type in the top-level scope.

```vb
dim v as int
```

You can assign a value to the variable when defining it.

```vb
dim v as int = 123
dim str as string = "hello"
```

You can define multiple variables in one line with one "dim" keyword, separated by comma. (and you can still use "=" to assign an initial value). 

```vb
dim v as int = 123, str as string = "hello", length as float
```

The type can be omitted and be inferred by the compiler in a variable definition when the definition has an initial value assigned. The above example code can be simplified to:

```vb
dim v = 123, str = "hello", length as float
```

Note that the variable "length" has no initial value assigned, so the type must be given.

### 2.1.2 Variable assignment

To use a variable, you should first define it with a specific type (or assign an initial value to it). For example,

```vb
dim v1 as int, v2 as float, v3 as string, v4 as int
```

You can assign values to variables by "=":

```vb
v1=123
v2=3.14
v3="birdee"
```

Note that in the above code, the value "birdee" which is surrounded by a pair of quotation marks (") is a string literal. The string literals will be explained later.

Variable does not allow to be assigned with incompatable types. For example, the following two lines of code are not allowed by Birdee.

```vb
v1="123"
v3=321
```

It is because "v1" is of int type, which cannot be assigned a string value. And "v3" is a string variable, and does not accept integers.

### 2.1.3 Operators

Birdee allows arithmetic(+,-,\*,/,%) and logical operators (&, && ,| , ||) and other operators in expressions. The meanings and precedence of these operators are shown below:


|  Operator |  Meaning |  Precedence |
|---|---|---|
|  * |  Multiplication  |  15 |
|  / |  Division |  15 |
|  % |  Remainder |  15 |
|  + |  Addition |  14 |
|  - |  Substraction |  14 |
|  < |  Less than |  11 |
|  > |  Larger than |  11 |
|  >= |  Larger than or equal |  11 |
|  <= |  Less than or equal |  11 |
|  == |  Value equal |  10 |
|  != |  Value not equal |  10 |
|  === |  Reference equal (for class objects/arrays) |  10 |
|  !== |  Reference not equal (for class objects/arrays) |  10 |
|  & |  Bitwise and |  9 |
|  ^ |  Bitwise xor |  8 |
|  \| |  Bitwise or |  7 |
|  && |  Logical and |  6 |
|  \|\| |  Logical or |  5 |
|  = |  Assignment |  4 |

You can use brackets "()" to change the default precedence.

TBD: explain Logical AND and OR

For value types (integers, floats, pointers, ...), the operators "==" and "===" are equivalent (so are "!=" and "!=="). For references (class objects and arrays), the operators "==" and "!=" call the methods "__eq__" and "__ne__" of the left hand side object and use the right hand side object as the parameter, which compare whether the value of objects are equal. The operators "===" and "!==" only compares the references themselves.

For now, we can write a bit more complex programs:

```vb
dim v1 as int, v1 as int, v3 as float
v1 = (12345 + 999) * 6789
v2 = v1 % 32
dim v4 as boolean = v2 > v1
println(int2str(v2))
println(bool2str(v4))
```

Note: "println", "bool2str" and "int2str" are system functions. "println" will print a line of string on the console (we have already used it in our "hello world"). "bool2str" and "int2str" are functions that convert boolean and int values to strings.

### 2.1.4 Operators for class types

The operators in the above section are originally for basic types like int, float and boolean. However, Birdee allow you to apply operators on class types. We will explain it later, but we should now introduce an operator for our old friend - the string class, which will be very useful. You can add (+) two strings by the operator "+" to concentrate one after another:

```vb
dim v1 = "birdee"
dim v2 as string
v2= v1 + " is awesome"
println(v2)
```

The above funtion concentrate strings "birdee" and " is awesome" and prints out a string "birdee is awesome".

### 2.1.5 Auto type conversion

If the types of the operands of an operator do not match, and the operands are both of numeric types (int, uint, float, etc.), Birdee compiler will try to do auto conversion. In an operator expression, the type with a smaller "promotion value" will be converted to the type with a larger "promotion value", and the resulting type of the expression will be the larger "promotion value" type. The promotion values for numeric types are listed below:

|  Type |  Promotion values |
|---|---|
|byte|-1|
|int|0|
|uint|1|
|long|2|
|ulong|3|
|float|4|
|double|5|

For example, 

```vb
dim a as byte = 1, dim b as long =3
b=a+b
dim c as float=0.1
dim d = c+b
```

The above program adds a byte (a) with a long (b). It will first convert the value of "a" to type long, and add with "b", resulting a long-typed value. Similarly, when adding "c" with "b", it will convert "b" to float and the result is in float type, making variable "d" a float variable.

Important note: The assignment operator does not do auto conversion like above! It will try to convert the value on the right of "=" (we call it Rvalue) to the variable on the left of "=" (called Lvalue), disregarding the promotion values.

### 2.1.6 String literals

We have met string literals in above examples. Characters surrounded by a pair of quotation marks (") is a string literal, which has the type of string. Birdee supports escape characters like "\\n", "\\\\".

Also, Birdee supports raw strings, which will disregard any escape characters. A raw string starts and ends with three apostrophes ('''). You can even have new lines in a raw string.

```vb
println("Hey\nThis is Birdee!")
println('''Hey
This is Birdee!''')
println('''Hey\nThis is Birdee!''')
```

The above program will output:

```vb
Hey
This is Birdee!
Hey
This is Birdee!
Hey\nThis is Birdee!
```

Note that the first two string literals are equivalent. The third string literal does not parse the escape character "\\n".

TBD: introduce other constants

## 2.2 Comment

Comments in the source code help you and other programmers to better understand the program. Note that comments are for humans, not for the compiler. The Birdee compiler will ignore the comments in a program when it is compiled. One way to write comments is to use "#", and it will let the compiler to ignore "#" and later characters in the source code until the end of the current line.

```vb
dim a as int = 3+4  # "a" is an integer with value 7
println(int2str(a)) # print the value of "a"
```

To write comments in multiple lines, you should use "##" to mark the start of the comment and use another "##" to mark the end of the comment.

```vb
## This program computes the value of 3+4,
and then put the value in the variable "a".
It finally print the value of "a" ##
dim a as int = 3+4  
println(int2str(a))
```

## 2.3 Function

A function in Birdee is a reusable block of code. To define a function in the top-level, use syntax like:

```vb
function {function_name} ([ {parameter1} as {type}, {parameter2} as {type}, ... ]) [as  {type}]
	...
end [function]
```

Note that we use symbols to define our syntax: "{ }" means names that you can define and "[ ]" means optional syntax which can be omitted.

A function with a returning value should specify the returning type at the end of the first line of function definition ("[as  {type}]"), while a function without returning value can omit it. A function can have zero or multiple parameters, with each parameter defined by "{parameter} as {type}" in the function definition. The "end" in the last line of the function definition marks the end of the function. To make Birdee look similar with the syntax of Visual Basic, you can write an additional (and optional) "function" word after "end", and the "function" word will be omitted by the compiler.

We have already met some functions like "println" and "int2str". They are functions provided and defined by Birdee.

We first show an example of a function doing addition:

```vb
function add (a as int, b as int) as int
	dim c = a + b
	return c
end

dim result=add(3,4)
```

The function "add" takes two parameters, "a" and "b", of integer type and returns an integer. In the body of the function, it adds the two parameters and return the result by the "return" keyword. In the last line, we call the funtion, and save the result in a variable. Note that unlike the code in the top-level, the code in a function will not be executed until the function is called.

To execute a function, use the funtion followed by a pair of brackets, with the parameters filled in, in order. If the funtion returns a value, you can use the function call expression as a value:

```vb
println(int2str(12345))
```

In the above example, "int2str(12345)" is a function call expression. The function "int2str" takes the integer "12345" as the input and returns a string of it. So the expression "int2str(12345)" itself is a string, and is used as the input of the function "println", to print the string in the console.

# 3. Flow Control

The syntax introduced till now allows programs to be executed sequentially. But how to let different parts of the program be executed under different conditions? How to execute some blocks of code for multiple times? The answer is by flow control!

## 3.1 Conditional Branches

### 3.1.1 If

The "if" syntax is used to execute a block of code when the condition is true. The basic syntax is:

```vb
if {condition} then
	...
end [if]
```

The "{condition}" should be an boolean expression (being true or false), such as "a>0", "a!=b && b>32" and so so. The code within an "if" block will be executed if the condition is true. To mark the end of the block of code, use "end" or "end if". No matter the condition is true or not, the program will continue at the line after "end" or "end if", after the "if" block is executed. The following example checks if the value of "a" is larger than 100. If so, it prints a line "a is larger than 100". The program will always print the value of "a" no matter what value "a" is.

```vb
if a>100 then
	println("a is larger than 100")
end
println("a is " + int2str(a))
```

You may want to wirte a program like this: if a condition is true, execute block A; Otherwise, execute block B. You can achieve this by the "if...else..." syntax. For example, we change the above program a little bit: if a is not larger than 100, we also want to print a line "a is no larger than 100":

```vb
if a>100 then
	println("a is larger than 100")
else
	println("a is no larger than 100")
end
println("a is " + int2str(a))
```

The "else" key word will mark the end of the block to be executed if true, and mark the start of the block to be executed if false.

In many cases, multiple conditions are to be considered. For example, a teacher may want to find the grade from a score. The grades are given according to the following table (assume the scores are integers):

|  Grade |  Score |
|---|---|
|A| 90-100|
|B|75-89|
|C|60-74|
|F|0-59|

A Birdee program can be written to solve the problem:

```vb
function find_grade(score as int) as string
	if score<=59 then
		return "F"
	else
		if score<=74 then
			return "C"
		else
			if score<=89 then
				return "B"
			else
				return "A"
			end
		end
	end
end
```

Yes, "if" blocks can be nested, but the above program is not a elegant way of solving this program. The nested "if...else..." blocks can be simplified by "else if" blocks:

```vb
function find_grade(score as int) as string
	if score<=59 then
		return "F"
	else if score<=74 then
		return "C"
	else if score<=89 then
		return "B"
	else
		return "A"
	end
end
```

The "else if" syntax saves some "end"s and make nested "if" blocks looks better.

## 3.2 Loop

### 3.2.1 For Loop

To make a block of code be executed for a specific times, "for loop" can be used. The basic syntax is:

```vb
for {variable} = {start} to {end}
	...
end [for]
```

The "{variable}" should be any Lvalue in integer type. {start} and {end} are any valid integer expressions. The {variable} will be incremented from {start} to {end} and the block of code in the for loop will be executed for ({end} - {start} + 1) times. If {end} < {start}, the loop will not be executed. The following code will print "hi! From i=1", "hi! From i=2", "hi! From i=3".

```vb
dim i as int
for i=1 to 3
	println("hi! From i=" + int2str(i))
end
```

The variable "i" is called loop variable, which is modified by Birdee language every time the body of the loop is executed. Note that internally, Birdee will generate code to increment the loop variable at the end of the loop body and compare the variable against the {end} expression to decide whether to run the loop body again.

You can combine the definition of loop variable with the for loop. For example, you can simply the above example to:

```vb
for dim i=1 to 3
	println("hi! From i=" + int2str(i))
end
```

However, the loop variables are defined in different scopes in the previous two examples. (What is "scope"? Will explain later.) Keep in mind that if you define a variable in a for loop (in the for ... to ..., or in the body of the loop), the variable can only be used within this particular for loop and is not available outside of it. For example, we add a line in the above example:

```vb
for dim i=1 to 3
	println("hi! From i=" + int2str(i))
end
println(i+1)  # Compiler will complain here!
```

Birdee compiler will recognize an error in the last line because variable "i" is only defined within the for loop.

Also note that {start} and {end} are not necessarily constants, they can be variables, function calls or whatever valid integer expressions.

If you do not want to include the {end} value in the for loop, you can use "till" key word instead of "to" key word:

```vb
for dim i=1 till 3
	println("hi! From i=" + int2str(i))
end
```

The above for loop will be executed twice, with i=1 and then 2.

You may want to jump out of the loop in some cases, where you can use the "break" key word to jump to the next line of the end of the loop:

```vb
for dim i=1 to 1000
	println("hi! From i=" + int2str(i))
	if i==2 then
		break
	end
end
println("End of the loop")
```

The "break" key word in the above program will let it jump to the line "println("End of the loop")". The you will see two lines with i=1 and 2 printed in console and a line "End of the loop", after the program is executed.

You can use "continue" key word to skip the rest of the loop body in the current iteration, and continue at the next iteration:

```vb
for dim i=1 to 3
	if i==2 then
		continue
	end
	println("hi! From i=" + int2str(i))
end
```

The above example will print 2 lines with i=1 and 3. Because when i=2, the loop is skipped.

You cannot use "break" and "continue" outside of loops.

### 3.2.2 While Loop

The "while" loop will execute a block of code repeatedly until a condition becomes "false". The syntax of it is:

```vb
while {condition}
   ...
end [while]
```

The "condition" should be an boolean-typed expression. Here we present an example for printing strings from a "black box". Assume that the "black box" contains some strings and you can call "get" function to fetch a string from the box, and you can call "has_next" function (which returns a boolean value) to find whether there are any strings in the black box. 

```vb
while has_next()
    println(get())
end
```

# 4. Scope and names

We first introduce a concept: basic block. A basic block is a block of code. The basic block in the highest-level is the top-level code; A simple "if-else" has two basic blocks: one for condition being true and one for condition being false; A for loop itself is a basic block. As you can see, basic blocks may have some children basic blocks.

Scopes defines where a name (for variable/function/class) can be used and is visible to the programmers. Every basic block has one cooresponding scope. When a name (for variable/function/class) is defined, the name will be added into the current basic block's scope. Scopes are maintained in a tree, where a parent scope may have zero or multiple children scopes. There are some simple rules for scopes in Birdee:
 1. The code in a child scope can reference all names (for variable/function/class) of its ancestor scopes - In a child basic block, you can use the functions/variables/classes defined in any ancestor basic blocks.
 2. The code in a parent scope is unaware of the names in a child basic block - In a parent basic block, you cannot use the variables (or functions, etc.) which is defined in a child basic block. You can define a variable in the parent basic block which have the same name of some variable in the child basic block.
 3. In the same scope, defining two variables/functions/classes with the same name is not allowed.
 4. In the child scope, it is allowed to define a variable (or function, etc.) which has the same name of some variables (or functions, etc.) in the ancestor scopes.
 5. When resolving a name, if the name is defined in some ancestor scopes or in the current scope, the variable (or function, etc.) defined in the lowest level of scope will be selected.

Note that the parameters of functions can be viewed as defined in the function's scope.

For more explanations, see comments:

```vb
dim a as int = 2
function compute(b as int) as int
	return a*b  # Okay because of rule 1
end

b=3 # Won't compile! Due to rule 2
if a==2 then
	dim c as float=123.2
end
c=333.0 # Won't compile! Due to rule 2

dim a as string # Won't compile! Due to rule 3

function show(b as int)
	dim a = "hi"  # Okay because of rule 4
	println(a + int2str(b))  # Okay because of rule 5, the definition in the current scope is selected
end
```

# 5. Array

An array is an ordered collection of values in the same type. To use an array type, you can append "[]" to other types and you will get a array of that type. See example:

```vb
dim arr1 as int[]
```

Here "arr1" is a variable of integer array type.

Arrays of objects are also allowed:

```vb
dim arr2 as string[]
``` 

You can declare arrays of arrays (multi-dimension array). Here is an example of two-dimension array:

```vb
dim arr2 as float[][]
```

To use an array, you should first allocate space for it, by "new" operator. The syntax is:

```vb
new {type}[ {number_of_elements} ]
```

For example, to create an array of integer with 10 elements:

```vb
dim arr as int[] = new int * 10
```

To create an [10x20] array of float, you can:

```vb
dim arr2 as float[][] = new float * 10, 20
```

Finally, you can access the array by "[ ]":

```vb
arr[0]=12
dim c = arr[0] + 23
arr2[1][3]=3.14
```

Note that surrounded by "[ ]" is the index of the array element you want to access. The index must be an integer type (int, uint, long, ulong, ...). Also, the index starts at 0 and ends at number_of_elements-1. If you create an array by "new int[10]", the valid index will be within [0 ~ 9].

The array variable is a reference to the array, not the array itself. So the following code:

```vb
dim arr as int[] = new int * 10
dim arr2 as int[] = new int * 10
arr2 = arr
```

will not copy the array of 10 elements to "arr2", but make the variable "arr2" points to the same array of "arr". So if we assign a value to an element of "arr", you can find the change by the variable "arr2", because both variables points to the same array!

```vb
dim arr as int[] = new int * 10
dim arr2 as int[] = new int * 10
arr2 = arr
arr[3] = 123
println(int2str(arr2[3])) # you will see "123"
```

Also note that variables for classes are also references. The same effect an occur in class variables too.

You can access some properties of an array by:

```vb
dim arr as int[] = new int * 10
println("The number of elements is " + arr.length()) #arr.length() gets the # of elements
dim ptr as pointer = arr.getRaw()                    #arr.getRaw() gets the native pointer of the array
```

# 6. Class

## 6.1 Basic definitions

A class is a structed collection of data. Related variables can be contained into a class. To define a class, use the below syntax:

```vb
class {class_name}
	...
end [class]
```

The body of a class ("..." in above syntax) can be declaration of member variables and member functions.
To define a member varibale, use the below syntax within the "class ... end":

```vb
public {variable_name} as {type}
```

or 

```vb
private {variable_name} as {type}
```

Note: current version of Birdee does not allow assigning initial values to the member variables. 

The "public" and "private" keywords specifies the access modifier to the variable. We will discusses about it a bit later. Now we write our first class:

```vb
class bird
	public name as string
	public weight as float
end
```

The class describes a bird with its name and its weight. You cannot use the member varibales until you create an instance of the class. To create an instance of "bird" class, use "new" keyword:

```vb
dim mybird as bird = new bird
mybird.name = "Birdee"
mybird.wright = 2.3
println(mybird.name)
```

The member variables can be accessed by a "." after an class instance expression, with the name of the member variable.
The above example creates an instance of class "bird" and assign it to a varable "mybird" (Note that the class name can be used as a type!). The example then assign the member variables of "mybird". The member variables belows to the instances of the class. Thus, you cannot use them without a reference to an instance.

## 6.2 Explanations of some terminologies

### 6.2.1 Class v.s. Class Instance v.s. Object

As defined above, a class is the definition of a structured data. A class (for example, "bird" class) is a type for some data.

Class instance is a piece of concrete data of some class. "string" is a class, and a string in Birdee "1234" is a class instance of string. Class instances are sometimes called "Objects".

Note that different instances of a class are independent with each other. Assigning the member variable of one instance will not affect the same member variable of others. 

### 6.2.2 Member variables & fields

They have the same meaning.

### 6.2.3 Member functions & methods

They have the same meaning.

### 6.2.4 Reference

Once an object is allocated in memory, how can you find it and operate on it? The answer is by "reference". A reference points to a instance of class (or an array). Variables of class/array types holds the references to the instances in the memory (e.g. dim mybird as bird). So coping variables of class/array types copies the references to the instances, instead of copying the object/array theirselves.


## 6.3 Member functions

Member functions can be defined within the scope of the class:

```vb
{access_modifier} function {function_name} ([ {parameter1} as {type}, {parameter2} as {type}, ... ]) [as  {type}]
	...
end [function]
```

It is similar to the definition of normal functions, except that member functions are defined in a class, and there is an "access_modifier" at the beginning of the function. The "access_modifier" can be "public", "private" or omitted (explained later). 

We write a member function in the above "bird" class:

```vb
class bird
	public name as string
	public weight as float
	public function fly()
		println("my name is "+ this.name + ". I am flying!")
	end
end
```

You can call "fly" on an instance of "bird" class:

```vb
dim mybird as bird = new bird
mybird.name = "Birdee"
mybird.wright = 2.3
mybird.fly()
```

The above example of "bird" class uses a keyword of Birdee "this" to represent the current instance calling the member function (see the line: println("my name is "+ this.name + ". I am flying!") ) . When the member function is called ( mybird.fly() ), "this" will be a reference to the instance pointed by "mybird". "this" keyword cannot be used outside the class definition. Also, in the member functions, to use the member variables, "this" keyword can be omitted. For example "this.name" can be simplified to "name", when name is a member variable of the same class. Also note that for a member function, if there is a local variable (variables defined in the body of a function or in the arguments) having the same name of a member variable, using the name will result in using the local variable. To use the member variable have a conflicting name, use "this.XXXXX" instead. (XXXXX is the conflicting name).

Note that the member functions cannot be accessed without an instance.

## 6.4 Access modifier

We will finally explain what is "private" and "public" in front of the member variables and functions. If a member variable or function is defined "private", no one can access it unless it is a member function of the same class, for example:


```vb
class bird
	public name as string
	public weight as float
	private secret_name as string
end

dim mybird as bird = new bird
mybird.secret_name="sadas"
```

The above code will not compile, because "secret_name" is a private member. Access control (making members private/public) is useful when you have some internal variables or functions that you do not want other people to have access to. But remind that a member function can always access all members of the same class, regardless of being private or public.

Note that a member function's access modifier can be omitted when defining it, and the access is set to "public" by default.

## 6.5 New with initialization

We can now create instances by "new". But what if we want to initialze the object while creating it? The syntax of "New with initialization" can be use.

```vb
new {class_name}.{method_name}([arg1,arg2,....])
```

The class_name is the name of the class of the instance to be created. The method_name is the member function name to be called after the creation of the object. The function should be a public function. Here is an example:

```vb
class bird
	public name as string
	public weight as float
	public void init(name as string, weight as float)
		this.name=name
		this.weight=weight
	end
end

dim mybird as bird = new bird.init("birdee",2.13)
```

The above example creating and initializing a "bird" object is equivalent to:

```vb
dim mybird as bird = new bird
mybird.init("birdee",2.13)
```

Note: the "New with initialization" will discard the return value of the called function and will always return the created instance.

When the class has a "\_\_init\_\_" method defined in the class body, users can use "New with initialization" in a simpler way. The following code:

```vb
dim obj = new SomeClass("hi")
```

will create an new instance of class SomeClass and call obj.\_\_init\_\_("hi") for initialization. 

If the "\_\_init\_\_" method has no arguments, users can further save the "(..)" for calling "\_\_init\_\_":

```vb
class SomeClass
    public function __init__()
    end
end
dim obj = new SomeClass   #__init__ will be called here.
```

Note that "\_\_init\_\_" must be a public function in the class.

## 6.6 Operator overload

Operator overload means you can apply basic operators (like +,-,\*,/,...) on you own class and define your classes' own behavior on them.

We are acutally familar with the use of operator overload, which is used in "+" operator of string. (Don't forget that "string" is simply a class defined by Birdee!). We can use "+" to concentrate two strings:

```vb
println("string A" + "string B")
```

There is no magic in it and Birdee implements it using operator overload.

To overload operator "+", you must define a special member function "\_\_add\_\_" in your class:

```vb
class complex
	public real as double
	public imaginary as double

	public function __add__(complex other) as complex
		return new complex:set(this.real + other.real, this.imaginary + other.imaginary)
	end

	public function set(real as double,imaginary as double)
		this.real=real
		this.imaginary=imaginary
	end
end

dim v1 = new complex:set(1,3), v2 = new complex:set(2,4)
dim v3 = v1 + v2
println(double2str(v3.real))
```

The above example defines a complex number class. It overloads "+" by the function "\_\_add\_\_". The function accepts another "complex" object and creates a new complex object as the result. It then creates two complex numbers (1,3) and (2,4), add them and store in variable "v3" and print the real part of the result. The line "dim v3 = v1 + v2" will be equivalent to:

```vb
dim v3 = v1.__add__(v2)
```

There are other operators can be overloaded. The operators and the functions to implement are listed in the below table:

|  Operator |  Function Name to implement |
|---|---|
|+|\_\_add\_\_|
|-|\_\_sub\_\_|
|*|\_\_mul\_\_|
|/|\_\_div\_\_|
|%|\_\_mod\_\_|
|==|\_\_eq\_\_|
|!=|\_\_ne\_\_|
|>=|\_\_ge\_\_|
|<=|\_\_le\_\_|
|>|\_\_gt\_\_|
|<|\_\_lt\_\_|
|\|\||\_\_logic_or\_\_|
|\||\_\_or\_\_|
|&&|\_\_logic_and\_\_|
|&|\_\_and\_\_|
|^|\_\_xor\_\_|
|!|\_\_not\_\_|


For a class object, if an operator is applied on it, the corresponding method will be called. If the method is not defined or it is private, a compile error will be raised.

For overloaded binary opeartors (operators with two opearnds), "A ? B", where "?" is any binary operators, is equivalent to "A.\_\_XXXX\_\_(B)", where "\_\_XXXX\_\_" is the corresponding method. For overloaded unary operators (operators with one operand), using them is equivalent to "A.\_\_XXXX\_\_()", where "\_\_XXXX\_\_" is the corresponding method.

# 6. Modules and Imports

Birdee programs can be encapsulated into modules. A module is a collection of functions, classes and global variables that can be invoked and used by other Birdee code. A similar concept for Birdee's module is the object files in C/C++ compilation systems. The main difference is that Birdee's modules contains metadata to describe the prototype of the exported functions, the definitions of the classes and the types of the exported variables in the module, while in C/C++, an object file is just a collection of code and variable, and users must write a header file or explicitly declare the variables and functions with "extern" keyword. Such header files are no longer needed in Birdee.

When a Birdee program is compiled by the "birdeec" compiler, the source code will be converted into a module, which consists of an object file (which can be linked with C/C++ object files) and a metadata file (\*.bmm file. "bmm" represents "Birdee Module Metadata") which describes the variables, classes and functions of the module. To use a module that already exists, users can use "import" keyword in the Birdee code. Note that a module can "import" multiple existing modules and all "import" should be writted in the beginning of the Birdee code before any other top level code. The the functions, the classes and the variables in the top-level of a module are called symbols. After importing a module, the symbols can be used in the current Birdee module. 

There are 4 ways to import a external module.

## 6.1 Module Import

The first form of syntax is:

```java
import {module_name}
```

The "module_name" is composed of directory names separated by dots ("."). The Birdee compiler will search the local file system for the module to be imported using the path provided by the "module_name". There are two ways setting the root path of searching the modules. One way is to set the "BIRDEE_HOME" environment variable in the operation system. The compiler will search "BIRDEE_HOME\bin\lib" for the target module. Another way is to set a module search path in the command line arguments for "birdeec" with "-l" switch. The compiler will first try to find the target module with root directory set by the command line arguments, then by the "BIRDEE_HOME" environment variable. For example, if the "BIRDEE_HOME" is set as "/home/menooker/birdee" and we have a "-l /sourcecode/mylib" argument in the command line, to resolve the code "import sys.net.socket" (let's assume there exists such a module), the compiler will first find "/sourcecode/mylib/sys/net/socket.bmm". If it does not exists, "/home/menooker/birdee/bin/blib/sys/net/socket.bmm" will be searched.

After importing with this syntax, users can use "{module_name}.{symbol_name}" to access the variables, functions or classes in the module. For example, 
```vb
import sys.net.socket
sys.net.socket.connect("192.168.0.1",999)
```

The "{module_name}.{symbol_name}" is called qualified name of a symbol. Please note that unfortunately, the module we are talking about here has not been implemented yet.

## 6.2 Symbol Import

The second form of syntax is:

```java
import {module_name}:{symbol_name}
```

This form of import will do "module import" just as the last section does. In addition, it will import a symbol name of a variable, function or class from the target module. Users can simply use "symbol_name" to access the the symbol instead of the long qualified name. For example

```vb
import sys.net.socket:connect
connect("192.168.0.1",999)
```

## 6.3 All Symbols Import

All symbols import will do "Symbol Import" on all symbols of the target module. The syntax is:

```java
import {module_name}:*
```

After all symbols import, the variables, functions and classes can be accessed using the names instead of qualified names. For example

```vb
import sys.net.socket:*
connect("192.168.0.1",999)
```

## 6.4 Auto Import

The compiler will automatically import all symbols from some core modules of Birdee, such as "birdee.bmm". "birdee.bmm" contains the core features like "string", "println".


Note that if a module is imported by any syntax above, the top-level code of the imported library will be executed exactly once.

# 7. Templates

We explain the use of templates with the following example. Assume we have a function doing addition on int:

```vb
function add(a as int, b as int) as int
	return a+b
end
```

What if we want a function adding floats? We may re-write an similar function:

```vb
function add(a as float, b as float) as float
	return a+b
end
```

What if we want a function adding strings, or custom class objects? Writing so many functions that is almost the same? We can use templates!

## 7.1 Function Templates

Templates can define more general version of functions. To define a function template, users should use the syntax:

```vb
function {function_name}[{placeholder1},{placeholder2},...]({arguments}) as {return type}
	...
end
```

The difference between normal functions and function templates is that function templates has "[...]" part for the template arguments. Here is an example for adding two paramters:

```vb
function add[T](a as T, b as T) as T
	return a+b
end
```

In the function header, we declare a placeholder for typename as "T", and we can use the placeholder as a type in the rest part of the function. To use the template function, add "[...]" to the function name to give the parameters to the placeholders. For example:

```vb
add[int](1 , 3)
add[string]("haha","yoyo")
add[float](1.2 , 3.4)
```

In addition, the placeholder in the function template can be actual constant values rather than typenames. As is shown above, to declare a typename placeholder, users need to insert an identifier in the "[...]" of the function header. Similarly, declare a constant value placeholder, insert "{identifier} as {type}" into "[...]". Note that Birdee only support basic types (integers/floats) and string as the type of constant value placeholder. For example, we modifier the template above a little:

```vb
function add[T,offset as int](a as T, b as T) as T
	return a+b+offset
end
```

We add a constant value placeholder "offset", and use it in the returned expression. Then we use it with:

```vb
add[int,3](1 , 3)
add[float,66](1.2 , 3.4)
```

However, the code "add\[string,123\]("haha","yoyo")" will not compile, since adding an integer to a string is not allowed. Also note that the arguments to the constant value placeholders can only be literal numbers/strings, such as "12.34" or 12.34.

Members functions of a class can also be a template:

```vb
class myclass
	private value as int
	public function add[T](v as T)
		value = value + v
	end
end
```

## 7.2 Class Templates

Similarly, one can define a class template with syntax:

```vb
class {class_name}[{placeholder1},{placeholder2},...]
	...
end
```

The placeholders can be similarly used in the scope of the class. Here is an example for a class for linked list:

```vb
class list[T]
	public head as list_node[T]
	public tail as list_node[T]
	public function push_back(v as T)
		dim node=new list_node[T]
		node.v=v
		node.next=null
		if head===null then
			head=node
			tail=node
		else
			tail.next=node
			tail=node
		end
	end
	public function create()
		head=null
		tail=null
	end
end

class list_node[T]
	public v as T
	public next as list_node[T]
end
```

You can use it with:

```vb
dim mylist = new list[string]:create()
mylist.push_back("hi")
println(mylist.tail.v)
```

Note that "list\[string\]" and "list\[int\]" are different types and not related.

## 7.3 Notes on Templates

Once users gives arugments to the templates's placeholders, the compiler will instantiate an instance of the templates. The template instance will be created only once for the same arugments to the placeholders in the same module. An instance of template will create an indenpendent segment of code and data structures that is not shared by other instances.

The whole source code for the templates will be copied into the metadata file of the module after compiled, for the use of other modules.

# 8. Compile-time scripts 

You can embed Python scripts in Birdee programs. The scripts are executed in compile time. Generally, the script is used for 

 * generating and compiling Birdee code with compile-time logic
 * altering the existing Birdee code

Compile-time scripts can completely replace macros and template-based meta-programming. In C++, these two features are useful but with limited functionalities. 

TBD

# Pointers

TBD
