# Constructor Function 
We can use constructor function to built an object using a function. It is completely a normal function but the only difference between a regular function and constructor function is that **we call it with the new operator**. Construction Function always starts with capital letter. We can only declare it as regular or expression function but not as arrow function as it doesn't have its own this keyword.** We can create as many different objects as we want.**
BTS when we call function using new operator :
1. New {} is created // empty object 
2. Function is called, this = {} // this keyword is the new empty object and it will point to new object
3. {} is linked to prototype
4. Function automatically returns {} // at this point object will not be empty

```javascript
const Person = function(firstName, birthYear){
    console.log(this); // this will point to empty object i.e. Person {}
//adding properties to object
    this.firstName = firstName; // convention is to keep property name same as argument 
    this.bYear = birthYear; // different property name will also work
};

const amit = new Person('Amit',1998); // storing returned object into a
console.log(amit);

const simran = new Person('Simran',1996);
const xyz = new Person('xyz',2000);
```
Take Person Constructor Function as a blueprint with which we are able to create new houses in real world (objects with actual data) 

amit , simran and xyz are instance of Person.
```javascript
console.log(amit instanceof Person); //true
```
