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

# Mutable array Declared with const keyword
AS you can see the above example like we declare the array with const keyword but we can mutate the array like changing array size by removing element ,pushing new element to the array so that means that the array is still not constant even after declaring it with const keyword so the reason 
 is in **JavaScript only primitive values are constant** so array is not primitive value
but if you see in depth what is happening is an array is declaring and reference of array is passed to name of the array which is variable 
so in actual that variable is a constant means we cannot again assign new array to that variable  like below you can see the example.

```javaScript
const arr = [1,2,3];
arr=[1,4,4,2] // it will not work as arr is a constant 
```

# Destructuring Array
Destructuring is a feature of ES6 and it is basically a way of unpacking the values from an array or an object into separate variables. 
```javaScript
const arr = [1,2,3];
const [a,b,c] = arr;
console.log(a); // 1
console.log(b); // 2
console.log(c); // 3
```
another example
```javaScript
const arr = [1,2,3,["amit","pal","Singh"]];
const [a,b,c,[firstName,middleName,lastName]];
console.log(a); //1
console.log(b); //2
console.log(c); //3 
console.log(firstName); //amit
console.log(middleName); //pal
console.log(lastName); //Singh
```

another example if we want to skip some values simply leave blank
 
```javaScript
const arr = [1,2,3];
const [, ,c] = arr;
console.log(c); // 3
```
