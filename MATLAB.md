## Syntax & Semantics

Operations
The operations in Matlab are distributed into 3 types (basic level)
* Element-wise Logical Operators - There are 3 logical operators as follows 
```
&
|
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
* Arithmetic Operators - There are 


## Data Structures & Libraries

MATrix LABoratory or commonly known as MATLAB is a proprietary multi-paradigm program language and a numeric computing environment. MATLAB has a good variety of data structures especially with arrays and matrices. We also use vectors and structures which is a unique concept in my opinion to learn about.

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
* Statistics & Machine Learning Tollbox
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

## Under the Hood
* MATLAB is an interpreted language which means that as soon as the code is given, It is executed immediately by MATLAB.
* There are special arrays which can only contain zero or only contain one in each element. 
```
zeroes (2,2)
ones (7,1)
```
* There is another type of array which randomly assigns a value from 0 - 1 
```
rand(7,7)
```