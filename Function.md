In JavaScript we have 3 types of function 
# Function Declaration
we can call this type of function even before delcaration as you can see

```javaScript
// calling the function  before declaration
display();
// function signature and body we have define
function display(){
        console.log("hello world");
}
```

# Function Expression
This type of function we pass the reference to some variable then we can access it 
and this function we cannot call before declaration , we can call this only after declaration

```javaScript
// function signature and body we have define
function display(){
        console.log("hello world");
}
// calling the function  before declaration
display();
```

# Arrow Function 
This type of function is used when we have one line statement function and 
arrow function don't have it's own this.

```javaScript
// single line arrow function example
console.log(()=>"hello world";) // this single line arrow function will implicitly return the hello world
const sum = (a,b)=>a+b // as this arrow function is single line this will also return the sum
// calling arrow function
const s = sum(9,10);
console.log(s);
```
While writing multiple line arrow function we need to return the value if needed
```javaScript
const sum =(a,b)=>{
const s = a +b;
return s;
}
// calling the sum function 
console.log(sum(1,2));
```

# Scope and the Scope chain

Scoping : How our program's variable are organized and accessed. "where do variables live?" or "Where we can access a certain variable and , where not".

**Lexical Scoping**: scoping is controlled by placement of functions and blocks in the code
 
**Scope** :Space or environment in which a certain variable is declared(variable environment in case of functions).There is a global scope, function scope and block scope.
**Scope of a variable**:Region of our code where a certain variable can be accessed.


**Global Scope** : outside of any function or block and
variables declared in global scope are accessible everywhere.
```javascipt
const me = "Amit";
var x =2;
let y =3;
```

**Function Scope** : variables are accessible only inside function , NOT outside and Also called local Scope.
```javaScript
function testing(){
const x = 2;
var y = 3;
let z = 4;
}
console.log(x) // reference error
console.log(y) // reference error
console.log(z) // reference error
```
**Block Scope** : variables are accessible only inside block( blocked scope ) like if block , else or any other blocks
**However this only applies to let and const variables!** , Functions are also blocked scoped (only in Strict Mode). var variables are if in block scoped then these variables will be accessible to parent function only not outside of parent function.
```javaScript
function testing(){
    if(true){
      var x = 2;// only accessible to its parent function 
      let y =3;
      const z = 4;
   }
console.log(x) // output 2
console.log(y) // reference error
console.log(z) // reference error
}

console.log(x) // reference error
console.log(y) // reference error
console.log(z) // reference error

// another example 
if(true){
    var x = 2;// here the parent is global or window 
      let y =3;
      const z = 4;
}

console.log(x) // output 2
console.log(y) // reference error
console.log(z) // reference error
```
Another example.
 
```javaScript
function testing(){
   function test(){
      var x = 2; // only applicable to block scoped now this variable is in function scoped
   }
test();
console.log(x) // reference error 
}

testing();
```
# Functions are not blocked scoped 

so if we are not using strict mode then if a function is defined in some block then we can access that function outside that block, means that defined function scope will be upto its parent in which the function is defined  , let us understand with an example.

```javaScript
//'use strict'; not using strict mode

function testing(){
       { 
                     function test(){
                                 {
                                      {{var x =3;}}
                                 }
                                 console.log(x);// will output 3
            
                         }
       }
      console.log(x); // reference error 
     test(); // we can access that function and will get output 3
}

testing();
```

Now the above example we will use again, but this time in strict mode and this means the function which is defined in a block is only accessible inside that block .

```javaScript
'use strict'; //using strict mode

function testing(){
       { 
                     function test(){
                                 {
                                      {{var x =3;}}
                                 }
                                 console.log(x);// will output 3
            
                         }
                     test();
       }
      console.log(x); // reference error 
     test(); // reference error
}

testing();
```

and we can also declare same name variable within inner scope and in inner scope only the newly created will be access with that name.
 
```javascript 
'use strict';

 const x = 3;
function testing(){
     const x = 4;
     {
         const x = 5
         console.log(x)// output 5
     }
     console.log(x); // output 4
}
 console.log(x) //output 3
testing();

// important example 
'use strict';

 const x = 3;
function testing(){
     const x = 4;
     {
         var x = 5 // give error same already declared because this var variable is not blocked scope only function scoped variable.
         console.log(x)// output 5
     }
     console.log(x); // output 4
}
 console.log(x) //output 3
testing();

```
## Hoisting and The TDZ(Temporal Dead Zone) 

**Hoisting**: Makes some types of variables accessible/usable in the code before they are actually declared . "Variables lifted to the top of their scope"

Before execution , code is scanned for variable declarations and for each variable , a new property is created in the environment object.

                                         Hoisted                        Initial Value                       Scope

    Function declaration                  Yes                            Actual Function                    block(in strict mode , otherwise function)

    var variable                          Yes                            undefined                          function 
    
    const and let variables               No                            <uninitialized>TDZ                   block

    Arrow function                                              Depends if using var or let/const


### Temporal Dead zone

The period of time during which let/ const variable cannot be accessed
```javaScript
if(true){
//console.log(`Jonas is a ${job}`); // Reference error cannot access job before initialization 
//const age = 2023 - 1998;
//console.log(age);
// the above three line code in this block is TDZ for job variable means we cannot accessed
const job = "teacher";
console.log(x); // reference error x is not defined 
}
```
If you see the reference error are different for job we are getting initialization error and for x we are getting not defined error because job is in temporal dead zone where it still initialized and where engine knows that it will going to be initialized soon and x is not created so it is giving not defined. Because before execution engine scanned the code and set the job variable in the variable environment to uninitialized .When the execution reaches the line where variable is declared and initialized, it is removed the from the temporal dead zone.

Why TDZ?
Make it easier to avoid and catch errors: accessing variable before declaration is bad practice and should be avoided .
Make const variable actually work.

# This Keyword
Every function has a execution context which includes **Variable Environment**, **Scope Chain** and **This keyword**.

This keyword/variable: 
1. Special variable that is created for every execution context (every function). Takes the value of (points to ) the **owner** of that function in which the this keyword is used.
2. This is not static. It depends on how the function is called, and it's value is only assigned when the function is actually called.

          Method  this = <object that is calling the method>
          Simple function call  this = undefined (in strict mode , Otherwise window in the browser)
          Arrow function(don't get their own this keyword)   this = < this of surrounding function (lexical this) >
          Event listener   this = <DOM element that the handler is attached to>

this will never point to function itself and also Not the its variable environment!
## This Keyword in practice 
```javaScript
// calling declaration function 
function display(){
console.log(this) 
}
display(); // calling display in global and if we are in strict mode
// then this will be undefined otherwise will point to window object in browser

// calling expression function 
const display1 = function(){
console.log(this);
}
display(); // display1 will behave same as declaration function 

// calling arrow function 
const display2 = ()=>{
console.log(this);
}
display2(); // as we know arrow function does not have their own this so it will look for 
// this in the scope chain so it will find the this of global which is pointing to windows.


// using in method
const john = {
name:"john",
method:function(){
console.log(this);
},
method1:()=>{
console.log(this);
}
}

john.method(); // will point to the john object
john.method1(); // as this is a arrow function which does not have it's own this so it will look into the scope chain and get the global this 
// pointing to windows object
```

## Taking some more difficult examples on this

1.example 
```JavaScript
var len = 4; // with var keyword variable is inserted into windows object.
function callback(){
    console.log(this.len);
}
const obj = {
    len:10,
    method:function(callback){
        callback(); // not invoking by some one global call and for this callback function this will point to windows object
    }
}

obj.method(callback); // obj invoked method and for method the this will point to obj

// output will be 4.
```

2. Example
```javaScript
const obj = {
   who: "hello",
    greet: function(){
        return `${this.who} World`;
    },
    greetings:()=>{
        return `goodbye ${this.hello}`;
    }
}
obj.greet(); // output hello World
obj.greetings(); // goodbye undefined.
```
In this example while accessing the arrow function as you it doesn't have its own this in the execution context so it will look into the scope and fine the  **this** of global scope which is window object in that window object as it will not find any property with name hello so it will give undefined.

3. Example 

```javaScript
var length = 6;
function callback(){
console.log(this.length);
}

const obj = {
    len:10,
    method:function(callback){
        arguments[0](); 
    }
}
obj.method(callback);
```
In this example calling callback function with arguments object which is owner and this time callback **this** will point to arguments object 
so will give the arguments length which is 1

4. Example 

```javaScript
var length = 6;
const callback=()=>{
console.log(this.length);
}

const obj = {
    len:10,
    method:function(callback){
        arguments[0](); 
    }
}
obj.method(callback);
```

This time we are using arrow function, as we know the arrow function don't have it's own **this** so callback function will look in scope chain and access the **this** of windows object and will output 6.


5. Example

This Example is with object destructuring 

```javaScript
const obj = {
    len:10,
    method:function(){
        console.log(this)
    }
}

obj.method() // this will point to obj object 
const {method} = obj;
method() // now the this will point to windows object 
}
```
after object destructuring why method this points to windows 
if you clearly observe we are calling a method through window means without through any object 

```javaScript
const obj = {
    name:"Amit Pal Singh",
    method:function(){
       // console.log("We are in method");
        console.log(this);
    }
}

const obj2 ={
    name: "simran",
    method:function(){
        const {method} = obj;
        method();
    }
}
obj2.method();
```
this time also it will point to windows because this time also it is invoked by windows means not by any object .

```javaScript
const obj2 ={
    name: "simran",
    method:function(){
        function greet(){
            console.log(this);
        }
    greet();
    }
}
obj2.method();
```
as we are calling greet method inside without through any object and if it is not in strict mode it will also point to windows because greet method is not invoked by any object so by default it will point to windows.



# passing multiple arguments to a function 
with rest operator we can achieve this 

```javaScript 
function display(...values){
console.log(values) // [1,2,3,4]
}
display(1,2,3,4);
```

as you know we can also use arguments right , but we cannot use arguments in arrow function 
```javaScript
const display = (...values)=>{
console.log(values) // [1,2,3,4]
}
display(1,2,3,4);
```
