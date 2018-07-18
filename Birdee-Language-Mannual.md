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
gcc -o hello hello.o birdee.o libBirdeeRuntime.a
```

Now we have our first Birdee program compiled in file "hello". Run it by:

```shell
./hello
```

## 2. Language Basics

In this section, the basic syntax the Birdee will be explained to build more complex programs.

## 2.1 Variables and expressions

Variables are holders for data. They have types specified when they are defined. There are basic types in Birdee, which include boolean, byte (8-bit signed integer), int (32-bit signed integer), long (64-bit signed integer), uint (32-bit unsigned integer), ulong (64-bit unsigned integer), float (32-bit float-point number), double (64-bit float-point number) and pointer (native pointer type). Complex types like array and class will be explained later. (Note: the class type "string" is one of the most commonly used class in Birdee, and we have already used it in our "hello world" example!)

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
|  === |  Compare equal (for class objects) |  10 |
|  & |  Bitwise and |  9 |
|  ^ |  Bitwise xor |  8 |
|  \| |  Bitwise or |  7 |
|  && |  Logical and |  6 |
|  \|\| |  Logical or |  5 |
|  = |  Assignment |  4 |

You can use brackets "()" to change the default precedence.

TBD: explain Logical AND and OR

TBD: explain "==", "==="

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

### 2.1.4 String literals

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

Note that the first two string literals is equivalent. The third string literal does not parse the escape character "\\n".

## 2.2 Comments

