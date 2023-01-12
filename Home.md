 # Welcome To the complete **JavaScript** Documentation 

 1. **Functions in JavaScript**

In JavaScript we have 3 types of function 
* Function Declaration
* Function Expression
* Arrow Function

### Function Declaration 

```javaScript
// function signature and body we have define
function display(){
        console.log("hello world");
}

// calling the function 
display();
```

We can also pass value and return the value from function declaration 
```javaScript
function sum(a,b){
const s = a+b;
return s;
}
// calling the function 

const s = sum(9,10)
console.log(s);
```

2 **Function Expression **

So in JavaScript everything is a object function is also a object , so we can also assign the reference of a function to variable
after that we invoke that function using that variable which hold the function reference 
so why we called it as a function expression because we are making a function as expression and assigning to variable.




