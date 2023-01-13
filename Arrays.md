# Declare Array in JS
in jS we have 2 ways declare array 
1. Normal way
```javaScript
const arr = [1,2,3];
cosole.log(arr);
```
2. using new keyword
```javaScript
const arr = new Array(1,2,3);
console.log(arr);
console.log(arr.length) // 3
```

# Methods
##  Push Method
this method will add the new element at the end and return the new updated length of the array

```javaScript
const arr = [1,2,3];
console.log(arr) // [1,2,3]
arr.push(4);
console.log(arr) // [1,2,3,4];
```
## unshift Method
Adding element at the start of array and return the new length of the array

```javaScript
const arr = [1,2,3];
console.log(arr) // [1,2,3]
arr.unshift(4);
console.log(arr);// [1,2,3,4]
```
## pop Method

Remove last element in the array and return the removed element 

```javaScript
const arr = [1,2,3];
console.log(arr) // [1,2,3]
arr.pop();
console.log(arr);// [1,2]
```
## shift Method
 Remove first element from the array and return the removed element 
```javaScript
const arr = [1,2,3];
console.log(arr) // [1,2,3]
arr.shift();
console.log(arr);// [2,3]
```
## indexOf Method
this method returns the first matching element index from the array
```javaScript
const arr = [1,2,3];
console.log(arr) // [1,2,2,4]
arr.unshift(4);
console.log(arr.indexOf(2));// 1
```
## include Method
 
this method takes one parameters and check weather that element is present in the array or not 
if the element is presented then it will return true or else will return false
```javaScript
const arr = [1,2,3];
console.log(arr.include(1)) // true
console.log(arr.include(10));// false
```


