# Manipulating css classes 
like how can we remove or add css class to some element in the html using javaScript

```html
<body>
<p class="class1 class2">We will display here some thing </p>
</body>
```
.classList we have object property which querySelector method will return 
and in this object we have all the class list and methods which we can use  manipulate the css classes
```javaScript
const obj = document.querySelector(".class1").classList // will return the object 
console.log(obj)
obj.remove("class1"); // this remove method will remove the given class from the element 
obj.remove('class2','class3') // this will remove multiple classes
```
we can also add the class in the element using js
```javaScript
const obj = document.querySelector(".class1").classList // will return the object 
console.log(obj)
obj.add("class1"); // this add method will add the given class from the element 
obj.remove('class2','class3') // this will remove multiple classes
```