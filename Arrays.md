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
# The spread operator (...)

The Spread operator allows an iterable to expand in places where 0+ arguments are expected. It is mostly used in the variable array where there is more than 1 value is expected. It allows us the privilege to obtain a list of parameters from an array.

Example: This example shows the  approach to concat the array into another array.
```javaScript

	// normal array concat() method
	let arr = [1,2,3];
	let arr2 = [4,5];
	
	arr = arr.concat(arr2); // first approach and will store the new reference array

	arr = [1,2,3,arr2[0],arr2[1]]; // manual approach and will store the new reference array
	console.log(arr); // [ 1, 2, 3, 4, 5 ]

```

but with spread operator you can see
```javaScript

	// spread operator doing the concat job
	let arr = [1,2,3];
	let arr2 = [4,5];
	
	arr = [...arr,...arr2]; // [1,2,3,4,5] the spread operator will expand array elements.
	console.log(arr); // [ 1, 2, 3, 4, 5 ]
```

Another Example 

```javascript 
 function display(one,two,three){
console.log(one); // valueOne
console.log(two); // valueTwo
console.log(three); // valueThree
}
let arr=["valueOne","valueTwo","valueThree"];
display(arr[0],arr[1],arr[2]); // manual approach
display(...arr) // with spread operator all the elements will expanded and pass as a individual arguments.
```

## Important Example 
if you want to copy and array to another array so you can do it with spread operator.

```javaScript
const arr = [1,2,3];
const arr2 = arr; // reference will be passed this way 
arr2[0] = 10;
console.log(arr); // [10,2,3]
// but with spread operator you can achieve this 
const arr3 = [1,2,3];
const arr4 = [...arr3];
arr4[0] = 10;
console.log(arr) // [1,2,3];
```
and same applicable for functions as well if you want to pass a array as a copy to a function so you can do it with spread operator suppose 
like that 
```javaScript
funtion display(arr){
arr[0] = 10;
console.log(arr) // [10,2,3];
}
let arr =  [1,2,3];
display(arr); // if we pass like that  means we are passing reference of that array
console.log(arr) // [10,2,3];
let arr2 =  [1,2,3]; 
display([...arr2]); // means we are passing new array in which we expanded arr2 elements and created a new reference and passed
console.log(arr2); // [1,2,3]
```

not only with with arrays work with all the iterables like string, lists ,maps, sets and not object 

with string 

```javaScript
const name = "Amit";
const arr =[...name];
console.log(arr) // ["A","m","i","t"]
```

# The rest operator 

if ... are placed on left of assignment operator then it will be used a rest operator and if used on right side it is used as spread operator

```javaScript
let arr =[1,2,3,4];
let arr2 = [...arr]; // it will be used as a spread operator
let [a,b,...others ] = arr // 
console.log(others) // it will display [3,4]
``` 
this rest operator will be used at the end of array while destructuring  and we can use only one rest operator in destructuring 

# The for of Loop

The JavaScript for of statement loops through the values of an iterable object.

It lets you loop over iterable data structures such as Arrays, Strings, Maps, NodeLists, and more:

```javaScript
const array1 = ['a', 'b', 'c'];

for (const element of array1) {
  console.log(element);
}

// Expected output: "a"
// Expected output: "b"
// Expected output: "c"

```
