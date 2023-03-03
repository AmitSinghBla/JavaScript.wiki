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
# Classes
Classes are just special type of functions. BTS it works like functions, thus we have class expression and class declaration.
All of the methods in the class outside of the constructor will be on the prototype of the object.
1. Classes are NOT hoisted
2. Classes are first-class citizens
3. Classes are executed in strict mode
```javascript
// Class expression
// const PersonCl = class {}

// Class declaration
class PersonCl {
    // method of class
    constructor(fullName, birthYear) { // arguments will be the properties of the object
      this.fullName = fullName;
      this.birthYear = birthYear;
    }
    // Methods will be added to .prototype property
    calcAge(){
        console.log(2023 - this.birthYear);
    }
    greet() {
        console.log(`Hey ${this.fullName}`);
    }
    
}

const amit = new PersonCl('Amit',1998);
console.log(amit); // PersonCl {fullName: 'Amit', birthYear: 1998}
amit.calcAge(); // 25
console.log(amit.__proto__ === PersonCl.prototype); // true

// PersonCl.prototype.greet = function () {
//   console.log(`Hey ${this.firstName}`);
// };
amit.greet();
```
# Setters and Getters
In JavaScript, there are two kinds of object properties:
Data properties
Accessor properties
```javascript
const student = {
    // data property
    firstName: 'Amit',
    // accessor property(getter)
    get getName() {    // getName() is created to access the property of an object.
        return this.firstName;
    },
    //accessor property(setter)
    set changeName(newName) {
        this.firstName = newName;
    }
};
// accessing data property
console.log(student.firstName); // Amit

// accessing getter methods
// when accessing the value, we access the value as a property.
console.log(student.getName); // Amit

// change(set) object property using a setter
student.changeName = 'Singh';
console.log(student.firstName); // Singh
```

# Inheritance between Classes and Constructor functions
We will make Student(Child) inherit from the Person(Parent). That mean Student can use Person methods
```javascript
// ---- INHERITANCE ----    ( btw prototype properties of 2 diff constructor functions )
// Parent
const Person = function(firstName, birthYear){
    this.firstName = firstName;
    this.birthYear = birthYear;
}
// Adding prototype property to Person
Person.prototype.calcAge = function (){
    console.log(2023 - this.birthYear, 'Inside Person Function');
}

// Child
const Student = function(firstName, birthYear, course){
//Duplicate code
    // this.firstName = firstName;
    // this.birthYear = birthYear;
    console.log(this, 'Inside Student function'); // Student {}
    // Person(firstName, birthYear); // Error, as we are calling constructor function as regular function whose this keyword is undefined
    // Solution : we need to manually set this keyword
    Person.call(this, firstName, birthYear); // this pointing to Student{}
    this.course = course;   
}
Student.prototype = Object.create(Person.prototype); // linking two prototype objects
// Student.prototype is empty as Object.create returns empty object. So now we can methods to Student.
// Adding prototype property to Student
Student.prototype.introduce = function(){
    console.log(`My name is ${this.firstName} and I study ${this.course}`);
}

const amit = new Student('Amit', 1998, 'CS');
amit.introduce();
amit.calcAge();

Student.prototype.constructor = Student;
console.dir(Student.prototype.constructor);

console.log(amit.__proto__);
console.log(amit.__proto__.__proto__);

console.log(amit instanceof Student); // true
console.log(amit instanceof Person); // true
console.log(typeof(Student)); // function
```
# Inheritance between Classes
```javascript
// Parent Class
class PersonCl {
    constructor(firstName, birthYear){
        this.firstName = firstName;
        this.birthYear = birthYear;
    }
    calcAge(){
        console.log('Amit age is' , 2023 - this.birthYear);
    }
}

// Child Class
class StudentCl extends PersonCl{
    constructor(firstName, birthYear, course){
        super(firstName, birthYear); // super function of parent class
        this.course = course;
    }
    introduce(){
        console.log(`My name is ${this.firstName} and I study ${this.course}`);
    }
}

const amit = new StudentCl('Amit',1998,'CS');
amit.calcAge();
amit.introduce();
```