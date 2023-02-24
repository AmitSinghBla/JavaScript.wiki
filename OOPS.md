# Constructor Function 
We can use constructor function to built an object using a function. It is completely a normal function but the only difference between a regular function and constructor function is that **we call it with the new operator**. Construction Function always starts with capital letter. We can only declare it as regular or expression function but not as arrow function as it doesn't have its own this keyword. **We can create as many different objects as we want.**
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
# Prototype
Each and every function in JavaScript automatically has a property called prototype that includes constructor functions. Every object that is created by a certain constructor function will get access to all the methods and properties that we define on the constructors prototype property.

```javascript
console.log(Person.prototype);
// Only one copy of calcAge function exists thus reusable
Person.prototype.calcAge = function(){
    console.log(2037 - this.birthYear);
};

amit.calcAge(); // amit doesn't contain the calcAge method but we are able to access because of prototypal inheritance
console.log(amit.__proto__); // to check prototype
console.log(Person.prototype.isPrototypeOf(amit)); // true

// .prototypeOfLinkedObjects

Person.prototype.species = 'Homo Sapiens';
console.log(amit.species);

console.log(amit.hasOwnProperty('firstName')); // true
console.log(amit.hasOwnProperty('species')); // false

```
Note - Any object always has access to the methods and properties from its prototype. Prototype of amit, simran and xyz is Person.prototype.
## Working
constructor function has a prototype property, which is an object and inside that object we have defined calcAge method. 
Person.prototype itself has a reference back to Person which is constructor Property. So, Person.prototype.constructor will point back to Person itself. Person.prototype is actually not prototype of person but of all the objects that are created through the Person function.
How an object is created : When we call any function with new operator the first thing will happen that an empty object will be created instantly.
this keyword in constructor function call is set to the new object. Inside function execution context this is the new empty object.