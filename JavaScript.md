## Introduction
* Syntax & Semantics
* Functions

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


 


