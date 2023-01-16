# Introduction
In array we cannot give name to the value. So, we use datastructure - Objects to give name to each value.
```javascript
const jonas = {
firstName: 'Jonas',
lastName: 'Smith',
age: 2023 - 1990,
profession: 'teacher',
friends: ['Peter', 'Steven', 'Michael'] //array within object.
}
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
console.log(jonas['firstName']); //need to specify the string in the square brackets
```