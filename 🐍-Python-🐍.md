# Introduction
* Syntax and Semantics
* Variables
* Assignment Statements
* String Operations
* Functions

## **Syntax and Semantics**

* No semi-colons needed for language.
* Indentation is very important and also makes code look real nice. 🥰 
* Python follows PEMDAS for mathematical convention.

## Variables
A lot of variable names are allowed but variables that begin with a number, contain 
an illegal character or is one of Python's keywords. 
   
##  Assignment Statements

       text = 'I am Batman.' (this is identified as a string)
       number = 7 (this is identified as an integer)
       number2 = 21.05 (this is identified as a floating point)
    
## String Operations
String Concatenation is as easy as
```
first = 'water'
second = 'bottle'
first + second
waterbottle
```
You can also do repetition
```
spam*3
spamspamspam
```
## Functions
A function is a named sequence of statements that performs a computation.
Python provides alot of functions. 
Some functions require a module needed to be imported 
```import math``` for math functions
Functions can also be user defined 

For example
```py
lyric1 = "Country Roads. Take me home"
def print_lyrics(lyric1):
   print(lyric1)
   print("To the place I belong")
```
The brackets in ```print_lyrics()``` can be used to have parameters in as well to be used.
To call the function 
```py 
print_lyrics(parameter)
```