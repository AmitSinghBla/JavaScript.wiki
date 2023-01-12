2 **Function Expression **

So in JavaScript everything is a object function is also a object , so we can also assign the reference of a function to variable
after that we invoke that function using that variable which hold the function reference 
so why we called it as a function expression because we are making a function as expression and assigning to variable.

```javaScript
const sum = function(a,b){
const s = a+b;
return(s);
}
// calling the function 
console.log(sum(15,14));
```
