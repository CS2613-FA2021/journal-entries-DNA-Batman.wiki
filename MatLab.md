## Syntax & Semantics

Operations
The operations in Matlab are distributed into 3 types (basic level)
* Element-wise Logical Operators - There are 5 logical operators as follows 
```
&
|
&&
||
~
```
* Relational Operators - There are 6 relational operators as follows
```
==
~=
>
<
>=
<=
```
* Arithmetic Operators - There are 14 arithmetic operators and can be viewed [here](https://www.mathworks.com/help/matlab/matlab_prog/matlab-operators-and-special-characters.html)

### Variables
* Variable names should start only with a letter.
* Variables should be assigned a value before they are used.
<br>Eg
```
bruh = 7;
```

### Comments
Commenting in Matlab is done by
* Using "%" for single line comments
* Using "%{" and "%}"

### Graphing
We can first generate bar graphs and pie chart.
```
%Bar Graph
bgraph = [10 25 30 50 65];
bar(bgraph);

%Pie Chart
pchart = [7 3 5 2 4];
pie(pchart);

```

## Data Structures & Libraries

MATrix LABoratory or commonly known as MATLAB is a proprietary multi-paradigm program language and a numeric computing environment. Matlab has a good variety of data structures especially with arrays and matrices. We also use vectors and structures which is a unique concept in my opinion to learn about.

### Matrices
Matlab mostly uses Matrices (we can see how popular it is by the name MATLAB itself). A matrix is a 2-D array where the elements are arranged in rows and columns. Other programming languages work with numbers one at a time mostly but MATLAB is designed to operate normally with matrices and arrays
```
Syntax

B = [21 34 57 45; 9 10 7 12]
```

### Arrays

**Cell Arrays**<br>
Cell arrays are basically an array that has a cell which can store any data type. This can be incredibly useful when we want to store nontabular data and want to access the data using numeric index. 
```
Syntax

Bruce = {57, "Batman", rand(7)}
```

 **MultiDimensional Array** <br>
MultiDimensional Arrays are basically an extension of 2-D arrays as multidimensional arrays have more than 2 dimensions. Each element is also accessed using numeric index.

We first create the multidimensional array by creating a 2-D array and then extending it
```
Syntax

A = [21 34 57 45; 9 10 7 12]
A(:;:;2) = [67 3 23 89; 14 35 78 2]
```

### Structures
Structure array is a data type which groups related data using fields (data containers). Structures are used to show information which is meant to be more complex than a normal array.
```
Syntax

person.name = "Bruce Wayne";
person.age = 35;
person.height = 188;
```

### Vectors
A vector is a one-dimensional array of number. MATLAB vectors uses linear algebra. MATLAB allows us to create 2 types of vectors. 
1. Row Vectors
2. Column Vectors

### Libraries
A block library is a collection of blocks that we can use from the built-in Simulink libraries. We can also make our own custom libraries for instances of blocks that we make.

Matlab on its own has a large amount of libraries which are called Add-On Toolboxes such as
* Statistics & Machine Learning Toolbox
* Curve Fitting Toolbox
* Control System Toolbox
* Signal Processing Toolbox
* Mapping Toolbox
* System Identification Toolbox
* Deep Learning Toolbox
* DSP System Toolbox

Other MATLAB libraries are
* Seawater Library for Python
* matlab-spec
* language-matlab-octave

## Supported Paradigms
As established before, Matlab is a multi-paradigm programming language. Matlab allows us to use some of the major programming paradigms such as

1. Functional Programming 
<br> This paradigm is where the code is binded to everything in functions. They are much easier to &nbsp; understand which also makes the testing and debugging of the code easier as well. Functional programming is mainly based on mathematical functions. Personally, didn't find it useful for any of the questions in the assignment so I did not dig deep into this paradigm as I did for Racket.
 
2. Imperative Programming
<br> The statements in this paradigm are used to change a program's state with the use of variables. Imperative Programming is on how the program must meet the requirements unlike declarative programming paradigm. This programming paradigm is a stepping stone to let other programming paradigms such as procedural and object-oriented programming paradigms.

3. Procedural Programming
<br> Procedural Programming elaborates that the program are built on an elaborate series of steps to be executed. They work on breaking down the program into smaller parts which is then arranged in a orderly manner of statements, functions and commands. Using Procedural Programming, code can be reused which lets the program be easily tracked. We use the procedural programming paradigm to to pass data to functions and then perform the method on the data that was passed.

4. Object-Oriented Programming
<br> This is a paradigm I am very familiar with as I have used it in the majority of language I learned. Object-Oriented Programming or OOP allows us to group data, functions into a single data or "object". Object-Oriented Programming is not really used here in Matlab especially for the assignments so I did not dig deep into this topic a lot due to this but the concept of OOP remains the same here as it does in Java and C++.


## Under the Hood
* Matlab is an interpreted language which means that as soon as the code is given, It is executed immediately by MATLAB.
* Matlab definitely helps understanding math by visualization as well and is mainly used to show us basically what our code does.
* An array is a contiguous block of memory. Resizing an array means allocating a completely new block of memory and copying the old over.
* There are special arrays which can only contain zero or only contain one in each element. 
```
zeroes (2,2)
ones (7,1)
```
* There is another type of array which randomly assigns a value from 0 - 1 
```
rand(7,7)
```
* There is a code called vectorized code where the operations on a vector is done at the same from a single statement.
* Struct arrays and Cell are arrays of pointers pointing to objects in memory. These blocks may or may not be contiguous. Growing one of these still copies data, but only the pointer array. The pointed elements can end up anywhere.
* Matlab has garbage collection.
