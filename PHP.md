# INTRO

PHP is a server-side scripting language designed specifically for the web.
According to Google’s Greg Michillie in May 2013, PHP
ran more than three quarters of the world’s websites, and that number had grown to over 82%
by July 2016.

# PHP tags
PHP tags tell the web server where the PHP code starts and finishes. Any text between the tags is interpreted as PHP.

`<?php ?>`

# Semicolon
Semicolons separate statements in PHP.

# Comments
```
/* Multiline
   Comment
*/
// singe line comment
# single line comment
```

# Functions
### Calling functions
`date('H:i, jS F')`
date is function, format is argument

# Variables
You can recognize variable names in PHP because they all start with a dollar sign ( $ ).
One of the features of PHP is that it does not require you to declare variables before using them. A variable is created when you first assign a value to it. You assign values to variables using the assignment operator ( `=` ).

## Variable declaration
`$variable_name = 'some string';`

The variables and strings concatenated together in each of the echo statements in the
sample script are different types of things. Variables are symbols for data. The strings are data themselves. When we use a piece of raw data in a program like this, we call it a literal to distinguish it from a variable. $variable_name is a _variable_, a symbol that represents some data. On the other hand, 'some string' is a _literal_.

## Variable scope
The term scope refers to the places within a script where a particular variable is visible.
The six basic scope rules in PHP are as follows:
* Built-in superglobal variables are visible everywhere within a script.
* Constants, once declared, are always visible globally; that is, they can be used inside
and outside functions.
* Global variables declared in a script are visible throughout that script, but not inside
functions.
* Variables inside functions that are declared as global refer to the global variables of the
same name.
* Variables created inside functions and declared as static are invisible from outside the
function but keep their value between one execution of the function and the next.
(We explain this idea fully in Chapter 5.)
* Variables created inside functions are local to the function and cease to exist when the
function terminates.

The arrays `$_GET` and `$_POST` and some other special variables have their own scope rules. They are known as _superglobals_ and can be seen everywhere, both inside and outside functions.

### Constants
A constant stores a value just like a variable, but its value is set once and then cannot be changed elsewhere in the script.

`define('OILPRICE', 10);`

Notice that the names of the constants appear in uppercase. This convention.
One important difference between constants and variables is that when you refer to a constant, it does not have a dollar sign in front of it `echo OILPRICE`.

`phpinfo();` - This function provides a list of PHP’s predefined variables and constants, among other useful information.

One other difference between variables and constants is that constants can store only boolean, integer, float, or string data. These types are collectively known as scalar values.

# Data types

In PHP, the type of a variable is determined by the value assigned to it.

## String
`'string'`

`"string"`

```
<<<theEnd
    line 1
    line 2
    line 3
theEnd
```

Heredoc syntax allows you to specify long strings tidily, by specifying an end marker that will be used to terminate the string. The following example creates a three-lines tring and echoes it. The token theEnd is entirely arbitrary. It just needs to be guaranteed not to appear in the text. To close a heredoc string, place a closing token at the start of a line. Heredoc strings are interpolated, like double-quoted strings.

### Concatenation
`echo 'concatenation' . ' test';` - single quotes
`echo "concatenation" . " test";` - double quotes

This period `.` is the string concatenation operator which adds strings (pieces of text) together.

### Interpolation 
`echo `"$var_name text";`
This process, replacing a variable with its contents within a string, is known as interpolation. **Note that interpolation is a feature of double-quoted strings only. You cannot place variable names inside a single-quoted string in this way.** 
PHP tries to evaluate strings in double quotation marks, resulting in the behavior shown earlier. Single-quoted strings are treated as true literals.

## Integer
Used for whole numbers

## Float (also called double)
Used for real numbers

## Boolean
Used for `true` or `false` values

## Array
Used to store multiple data items

## Object
Used for storing instances of classes

## NULL
Variables that have not been given a value, have been unset, or have been given the specific value `NULL` are of type `NULL`.

## resource
Certain built-in functions (such as database functions) return variables that have the type
resource. They represent external resources (such as database connections). You will almost
certainly not directly manipulate a resource variable, but frequently they are returned by
functions and must be passed as parameters to other functions.

## callable
Callables are essentially functions that are passed to other functions

## Type Casting
This feature works identically to the way it works in C. You simply put the temporary type in parentheses in front of the variable you want to cast.
`$some_var = 0;`
`$some_other_var = (float)$some_var;`

# Operators
Operators are symbols that you can use to manipulate values and variables by performing an
operation on them. In general, operators can take one, two, or three arguments, with the majority taking two.
For example, the assignment operator takes two: the storage location on the left side of
the = symbol and an expression on the right side. These arguments are called operands—that is, the things that are being operated upon.

## Arithmetic Operators
```
$result = $a + $b
$result = $a - $b
$result = $a * $b
$result = $a / $b
$result = $a % $b
// = Assignment Operator
```

### Values Returned from Assignment
`$a + $b`

the value of this expression is the result of adding the $a and $b variables together. Similarly, you can write
`$a = 0;`

The value of this whole expression is zero.
This technique enables you to form expressions such as

`$b = 6 + ($a = 5);`

This line sets the value of the $b variable to 11. This behavior is generally true of assignments:
The value of the whole assignment statement is the value that is assigned to the left operand.
When working out the value of an expression, you can use parentheses to increase the
precedence of a subexpression, as shown here. This technique works exactly the same way
as in mathematics.

### Combined Assignment Operators
`$a += $b` etc.
`$a .= $b`
`++`

## Reference Operator
The reference operator ( & , an ampersand) can be used in conjunction with assignment.
Normally, when one variable is assigned to another, a copy is made of the first variable and
stored elsewhere in memory. For example,
$a = 5;
$b = $a;
These code lines make a second copy of the value in $a and store it in $b . If you subsequently
change the value of $a , $b will not change:
$a = 7; // $b will still be 5
You can avoid making a copy by using the reference operator. For example,
$a = 5;
$b = &$a;
$a = 7; // $a and $b are now both 7
References can be a bit tricky. Remember that a reference is like an alias rather than like a
pointer. Both $a and $b point to the same piece of memory. You can change this by unsetting
one of them as follows:
unset($a);
Unsetting does not change the value of $b (7) but does break the link between $a and the
value 7 stored in memory.

## Comparison operator 
The comparison operators compare two values. Expressions using these operators return either
of the logical values true or false depending on the result of the comparison.

`$a == $b` to test whether the values stored in $a and $b are the same. The result returned by this expression is true if they are equal or false if they are not.

## Logical operators
! NOT !$b Returns true if $b is false and vice versa && AND $a && $b Returns true if both $a and $b are true ; otherwise false
|| OR $a || $b Returns true if either $a or $b or both are
true ; otherwise false
and AND $a and $b Same as && , but with lower precedence
or OR $a or $b Same as || , but with lower precedence
xor XOR $a x or $b Returns true if either $a or $b is true, and false
if they are both true or both false.
The and and or operators have lower precedence than the && and || operators. We cover
precedence in more detail later in this chapter.
### The Ternary Operator
The ternary operator ( ?: ) takes the following form:
`condition ? value if true : value if false`
`($grade >= 50 ? 'Passed' : 'Failed')`
This expression evaluates student grades to 'Passed' or 'Failed' .

## Array operators
+ Union $a + $b Returns an array containing everything in $a
and $b
== Equality $a == $b Returns true if $a and $b have the same key
and value pairs
=== Identity $a === $b Returns true if $a and $b have the same key
and value pairs in the same order and of the
same type.
!= Inequality $a != $b Returns true if $a and $b are not equal
<> Inequality $a <> $b Returns true if $a and $b are not equal
!== Non-identity $a !== $b Returns true if $a and $b are not identical

## The Type Operator
The `instanceof` operator allows you to check whether an object is an instance of a particular class. `if ($myObject instanceof sampleClass)`

One to note is the identical operator ( `===` ), which returns true
only if the two operands are both equal and of the same type. For example, 0=='0' will be
true, but 0==='0' will not because one zero is an integer and the other zero is a string.



# Understanding Precedence and Associativity
In general, operators have a set precedence, or order, in which they are evaluated. Operators
also have associativity, which is the order in which operators of the same precedence are
evaluated. This order is generally left to right (called left for short), right to left (called right for
short), or not relevant.
Table 1.7 shows operator precedence and associativity in PHP. In this table, operators with the
lowest precedence are at the top, and precedence increases as you go down the table.
Table 1.7
Operator Precedence in PHP
Associativity Operators
left ,
left Or
left Xor
left And
right Print
left = += -= *= /= .= %= &= |= ^= ~= <<= >>=
left ? :
left ||
left &&
left |
left ^
left &
n/a == != === !==
3738
Chapter 1 PHP Crash Course
Associativity Operators
n/a < <= > >=
left << >>
left + - .
left * / %
right !
n/a Instanceof
right ~ (int) (float) (string) (array) (object) (bool) @
n/a ++ --
right []
n/a clone new
n/a ()

# Using Variable Handling Functions
Most of the variable functions are related to testing the type of function. The two most general are gettype() and settype(). They have the following function prototypes; that is what arguments expect and what they return:
string gettype(mixed var);
bool settype(mixed var, string type);
To use settype() , you pass it a variable for which you want to change the type and a string
containing the new type for that variable from the previous list.

is_array() —Checks whether the variable is an array
■ is_double() , is_float() , is_real() (All the same function)—Checks whether
the variable is a float
■ is_long() , is_int() , is_integer() (All the same function)—Checks whether
the variable is an integer
3940
Chapter 1 PHP Crash Course
■ is_string() —Checks whether the variable is a string
■ is_bool() —Checks whether the variable is a boolean
■ is_object() —Checks whether the variable is an object
■ is_resource() —Checks whether the variable is a resource
■ is_null() —Checks whether the variable is null
■ is_scalar() —Checks whether the variable is a scalar—that is, an integer, boolean,
string, or float
■ is_numeric() —Checks whether the variable is any kind of number or a numeric string
■ is_callable() —Checks whether the variable is the name of a valid function.


To use gettype() , you pass it a variable. It determines the type and returns a string containing
the type name: bool , int , double (for floats, confusingly, for historical reasons), string ,
array , object , resource , or NULL . It returns unknown type if it is not one of the standard
types.


# Web
```
$_POST
$_GET
$_REQUEST
```
`$_POST`/`$_GET` is an array containing data submitted via an HTTP POST/GET request.
In addition, a combination of all data submitted via GET or POST is also available through `$_REQUEST` . These arrays are some of the _superglobal_ arrays
