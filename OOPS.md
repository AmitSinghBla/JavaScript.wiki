# Constructor Function 
We can use constructor function to built an object using a function. It is completely a normal function but the only difference between a regular function and constructor function is that **we call it with the new operator**. Construction Function always starts with capital letter. We can only declare it as regular or expression function but not as arrow function as it doesn't have its own this keyword.
BTS when we call function using new operator :
1. New {} is created // empty object 
2. Function is called, this = {} // this keyword is the new empty object and it will point to new object
3. {} is linked to prototype
4. Function automatically returns {}
