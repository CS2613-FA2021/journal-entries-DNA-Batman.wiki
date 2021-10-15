## Introduction
* Syntax & Semantics
* Functions
* Objects
* Classes
* Anonymous Functions
* Under the Hood

(Week 1)
## Syntax & Semantics
* JavaScript uses keywords _var_, _let_ and _const_ to declare their variables.
* We do not need to declare the datatype of the variable.
* **_var_** is used to create variables and is function scoped. Example provided
> ```js
> console.log(num)
> var num = 7
> console.log(num)
This would give the output.
> ```
> undefined
> 7
* _**let**_ is also used to create variables and is block scoped ( Cannot be accessed outside a block).
> ```js
> console.log(num)
> var num = 7
> console.log(num)

 This will lead to a 
 reference error for _num_  not being defined.

* Variable names or Identifiers can start with a letter, underscore or a dollar sign. It can not start with a number
* Commenting works the same as Java
* String concatenation works identical to python.

## Functions

* Printing statement to receive statement
```js
prompt("How are you?")
```
* while, do while and for loops follow the same syntax as Java
* can also use `break;` statements to get out of loops as well

* Defining a Function (User Defined Functions)
 Syntax
```js
const function_name = function(parameters if any){
    //function stuff
    return value; //if needed 
};
```
OR
```js
function function_name (parameters if any){
   //function stuff
   return value; //if needed
}
```
* You can also nest functions.
 
(Week 2)
## Objects
Almost everything in JavaScript is an object such as
* Booleans, Numbers and Strings can be objects. (When it is defined with the new keyword)
* Dates, Maths, Arrays, Functions, and Regular expressions are always objects.
* Objects written as name value pairs are similar to
  1. Hash tables in C
  2. Hash maps in Java
Primitive datatypes such as Strings, number, boolean, null and undefined are used in JavaScript. Primitive values holds no properties or methods and are immutable.

Creating a JavaScript Object
There are multiple ways to create a object

```js
const superhero = {
  firstName: "Bruce"
  lastName: "Wayne"
  age: 36
  eyeColor: "blue"
};
```

Objects are mutable, they are addressed by reference.

## Classes
JavaScript classes aren't objects.

> Using the Constructor Method
> * It should have the exact name "constructor"
> * It is executed automatically when a new object is created
> * It is used to initialize object properties
> * Not defining the constructor method will make JavaScript add an empty constructor method.

Class methods use the keyword class, add a constructor and can add any number of methods in the class very similar to Java as well. 
We use the `extend` keyword to inherit methods from another class and their variables can also be inherited using super almost exactly like Java.

Syntax

```js
class className {
  constructor(){
    ...
  }
  method(){
    ...
  }
}
```

Creating a Class Object
```js
let variablename = new className (parameters..);
```

## Anonymous Functions
Anonymous functions are functions without a name.
They are mainly used as arguments for other functions 

Syntax using immediately invoked function
```js
(function() {
  console.log("Flash is pretty cool.")
})();
```

Syntax using Arrow functions
```js
let add = (a,b) => a + b;
```

 ## Under the Hood
It is often said that if a person understands objects in JavaScript, you understand JavaScript.

Using the Object literal method for creating an object improves readability, simplicity and execution speed.
