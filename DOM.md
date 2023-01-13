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

# Handling an "ESC" keypress Event

In order to handle Keyboard events we still need to use addEventListener() method, Keyboard Events are so called Global Events because they do not happen on one specific element and for global events like keyboard events we usually listen on the whole Document(object or parent or big Object )
so when we add Event on Document that means we listen that event everyWhere
Example
and for Keyboard we have 3 types of events 


1 keypress when we press the continuously this event will trigger
```javaScript
document.addEventListener('keypres',function(){
console.log("keypress Event");
});
```
2 keyup when we press the key and lift up the finger  then the event will trigger 
```javaScript
document.addEventListener('keyup',function(){
console.log("keypress Event");
});
```
3 keydown is trigger as soon as we down the key
```javaScript
document.addEventListener('keydown',function(){
console.log("keypress Event");
});
```

