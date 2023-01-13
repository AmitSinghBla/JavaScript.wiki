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







