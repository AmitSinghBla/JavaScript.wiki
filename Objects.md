# Introduction
In array we cannot give name to the value. So, we use datastructure - Objects to give name to each value.
```javascript
const jonas = {
firstName: 'Jonas',
lastName: 'Smith',
age: 2023 - 1990,
profession: 'teacher',
friends: ['Peter', 'Steven', 'Michael'] //array within object.
};
//jonas object is having 5 properties, each having some value.
console.log(jonas); //will print all properties and values of the object
```
# Notation
It is used to get property from an object. There are two types of notations : 
## Dot Notation
```javascript
console.log(jonas.firstName); // '.' operator will go to jonas object to retrieve the specified property
console.log(jonas.friends.length); // '.length' returns the length of an array
```
## Bracket Notation
```javascript
console.log(jonas['firstName']); //we need to specify the string in the square brackets
```
### Expression within brackets
```javascript
const nameKey ='Name';
console.log (jonas['first' + nameKey]); //we can put any expression in the square brackets
console.log(jonas['last' + nameKey]);
```
### Prompt 
It returns string which we need to store into a variable.
```javascript
const interestedIn = prompt("What do you want to know about Jonas? Choose between firstName, lastName, age, profession, and friends");
console.log(jonas[interestedIn]); // interestedIn is prompt variable which will be evaluated.
// if this expression exists then it will be automatically true
```
# Adding new properties
```javascript
jonas.location = 'Spain'; //using dot operator
jonas['twitter'] = '@jonasSmith'; //using bracket operator
```
# Method
Any function attached to object is called method. Name of the function will be treated as a property of the object. 
## Passing argument maunally
```javascript
const jonas = {
firstName: 'Jonas',
lastName: 'Smith',
birthYear: 1990,

calcAge: function(year){
const age = 2023 - year; 
return age; //returned value needs to be printed in console.
}
};

console.log(jonas.calcAge(1990)); //accessing method using dot operator
console.log(jonas['calcAge'](1990)); //accessing method using bracket operator
```
## Passing argument using this 
this keyword refers to an object.
```javascript
const jonas = {
firstName: 'Jonas',
lastName: 'Smith',
birthYear: 1990,

calcAge: function(){
//here this is pointing to jonas object
this.age = 2023 - this.birthYear; //assigning the calculated value into a new property - age
return this.age;
}
};
console.log(jonas.calcAge()); //accessing method using dot operator
console.log(jonas['calcAge']()); //accessing method using bracket operator
```

# Destructuring Objects

We need to give exact same variable name which matches with the property name that we need to retrieve from the object

```javaScript
const obj = {
firstName:"Amit",
middleName:"Pal",
lastName:"Singh"
}
const {firstName,middleName,lastName} = obj;
console.log(firstName,middleName,lastName) // AmitPalSingh
// if we  want to give different name 
const {
firstName : fname,
middleName: mName, 
lastName:lName} = obj;
console.log(fname,mName,lName) // AmitPalSingh
```
## How to destructure object inside a object 

```javaScript
const obj = {
    name:"name1",
    obj2:{
        name:"name2"
    }
}
const {name, obj2: {name:name2}} = obj; // inside statement say like obj2 = again destructuring 
console.log(name,name2); // name1name2
```

# Spread Operator (...)
with spread operator you can copy and object into another object like that 

```javaScript
const obj = {
name : "Amit"
rollNo : 10
}
const obj2 ={...obj,class:"10th"} // in which we expanded obj object and added one new property to it as well
obj2.name = "changed";
console.log(obj) // {name:"Amit",rollNo:10}
console.log(obj2) // {name:"changed", rollNo: 10 , class:"10th"}

```


# REST operator 

We can use this operator in destructuring the object

```javaScript
let obj = {
    name:"Amit Pal Singh",
    rollNo:10,
    class:"10th"
}
const {name,...obj2} = obj
const {name,...obj2} = {...obj} // this will be same as above statement 
// because this will spread obj and store into new object and assign 
console.log(obj2); //{rollNo:10,class:"10th"}
```

and  if we want to sent object as a copy to a function 

```javaScript
let obj = {
    name:"Amit Pal Singh",
    rollNo:10,
    class:"10th"
}
function display({...obj2}){
    obj2.name = "sss";
    console.log(obj2); //{ name: 'sss', rollNo: 10, class: '10th' }
}
display(obj);
console.log(obj);//{ name: 'Amit Pal Singh', rollNo: 10, class: '10th' }

```

copy an object into another 

```javaScript

// first way with destructuring means with Rest operator.
let obj = {
    name:"Amit Pal Singh",
    rollNo:10,
    class:"10th"
}
 
 const obj2 = {...obj}
 
obj2.name = "sss";
console.log(obj); //{ name: 'Amit Pal Singh', rollNo: 10, class: '10th' }
console.log(obj2); //{ name: 'sss', rollNo: 10, class: '10th' }

// second way spread operator 
let obj = {
    name:"Amit Pal Singh",
    rollNo:10,
    class:"10th"
}
function display(obj2){
    obj2.name = "sss";
    console.log(obj2); //{ name: 'sss', rollNo: 10, class: '10th' }
}
display({...obj});
console.log(obj);//{ name: 'Amit Pal Singh', rollNo: 10, class: '10th' }

```