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