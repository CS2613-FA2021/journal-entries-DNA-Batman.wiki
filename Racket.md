## Syntax & Semantics
### Operations
The operations in Racket are always done through functions. The order of writing the mathematical operations appear to be following a version of the polish notation as the operator is written first and then the variables. 

Eg
```
 (+ 9 10)
```
### Variables
* Variables in Racket are initialized with the keyword define. They can also be changed using the command set!
* Strings are a fixed-array length which consists of characters. 
* Numbers used in Racket are all complex numbers. It can go from negative infinity to positive infinity.

Eg 
```
(define x 10)
```

### Comments
Commenting in Racket is done by 
* using semicolons for lines
* #| and |# for commenting multi line code

### Functions
Functions are defined with the same syntax as variables

```
(define (nameOfFunction i))
```
It can be called using 
```
(nameOfFunction 7)
```

### Recursions
Recursions is a very important part in racket. The idea of recursion also surfaces with data structures that defined partly in terms of themselves.

### Language
We can also set the racket language needed to be used. 
* The racket language will give us the normal feature set.
* The slideshow language can be used to design and draw shapes
 Example setting the language to this 
```
#lang racket
;This is for setting it to the normal racket language

#lang slideshow
;This is for setting it to the slideshow racket language
```

## Data Structures & Libraries

Racket has a good variety of data structures which have their benefits over the other data structures depending on the type of task needed to be done.
### Some of the Data Structures are as follows

### Pairs
A pair holds 2 values only. The car and cdr procedures of the data structure extract the first and second element of pair

### List
Lists can hold any number of value. It uses pairs as a combination to create a linked list which then as mentioned can hold any number of value. 

### Vectors
A vector is an array of values which are indexes by locations. The length of a vector is always fixed.

### Hash tables 
A hash table is a mapping of keys which can be any data type by themselves. Hash tables are mutable. There are different syntaxes for writing immutable hash tables and mutable hash tables

### Structure Types
A structure type is a user-defined data structure with an arbitrary number of fields. The disadvantage of a structure type is that it is very distinct and hence can't be used with library functions.
 
Racket Libraries are basically module declaration which is available as a collection of prewritten code which is available to the users to avoid errors. 
Racket lets the user have a wide variety from web server apps to scientific simulation software.
Libraries which are present in the collections will need to be referenced with lib paths.

Any identifier provided by the racket is supposed to be available by default in typed/racket. 

## Supported Paradigms
Racket is a language which is fully functional. Everything done in Racket is functional which goes from the most basic of arithmetic operations to the most complex ones are done by writing functions. 

To write functions in Racket, we can split it into multiple ways of writing. Each way of writing the function has an advantage over the other depending on the type of task needed to be done.

1. Normal Functions
  These functions are mostly used for simple functions and would only depend on the 
  parameters passed in to the function. Normal Functions or pure functions may prove to 
  have a higher level of obscurity which would prove difficult to the user reading the 
  code.
2. Recursion Functions
  Using recursion functions normally in any language in the beginning is quite 
  frightening but having a good amount of experience with recursions made writing 
  recursions here not as difficult as well. Recursions can also sometimes lead to the 
  code being less optimized.
3. Referential Transparency
4. First-class Functions
  First-class functions are basically using functions and passing that function to 
  another function as a parameter. 

Racket has Object Oriented Programming and lets the user build their own objects using classes. Classes are used in the same way as used in Java just the syntax for it is different. I am most comfortable with the Object Oriented Programming as I have learnt it with most of the languages. 

Racket also supports Functional Reactive Programming and Language Oriented Programming which uses macros.

### Functional Reactive Programming
It is used for reactive programming which uses the building blocks of functional programming. Functional Reactive Programming is used for GUI's which is used for designing the functions 

### Language Oriented Programming
This is a very abstract programming type as we basically create a new language and use that language to solve the problem/task. Rackets supports a wide variety of Language Oriented Programming to help the users. 

## Under the Hood

* We can not print statements or variables in Racket. Using a function or a variable will output the statement or return type. 

* Racket supports Garbage collections and allows explicit memory allocation.

* Macros have a very important part in Racket as they make the transformations for compiler-style easier for the users. 

* With the start of every Racket file, it would start with the `#lang ...` where ... would be the language needed for the program the code is written for. The language of a program can be set once during the entirety of the code in the file.

* Racket is a compiler language. A compiler language means that the code is converted to machine language which means it is converted to a language readable by the computer. 
 

 