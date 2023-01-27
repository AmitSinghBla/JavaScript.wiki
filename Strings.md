# String are iterable and are same as arrays 

```javaScript 
const airline = "Tap Air Portugal";
const plane = "A320";

// same way we can access like arrays 
 
console.log(plane[0]); //A
console.log(plane[1]); // 3 
console.log(plane[2]); // 2
console.log(plane[3]); // 0

// methods
 
console.log(airline.length); // 16
cosole.log("B112"[0]) // B
console.log("B112".length) // 4

console.log(airline.indexOf('r')); //6
console.log(airline.lastIndexOf('r')); // 10
console.log(airline.indexOf("Portugal"); // 8 
console.log(airline.indexOf("portugal"); // -1 because is case sensitive
console.log(airline.slice(4)); //return the substring from this index    Air Portugal

console.log(airline.slice(4,7)); // upto 6 index will give last one is not included so the output will be : Air

```

Now why this indexOf method need 

```javaScript

const airline = "Tap Air Portugal";

console.log(airline.slice(0,airline.indexOf(" "))); // Tap

console.log(airline.slice(airline.lastIndexOf(" ")+1)) // Portugal

```

as you know in js negative index also points to reverse string 
like 
```javaScript

const airline = "Tap Air Portugal";

console.log(airline.slice(-1)) // l
console.log(airline.slice(-2)); // al
console.log(airline.slic(1,-1)); // ap Air Portuga

```

example : let's create a one passenger name and correct it 

```javaScript
function correct(name){
    let lowerName = name.toLowerCase();
    const correctName = lowerName[0].toUpperCase() + lowerName.slice(1);
    return correctName;
}
correct("amit"); // Amit
console.log("     Amit Pal Singh    ".trim()); // remove the space from start and end output:Amit Pal Singh
}


```

## Replace method
 only the first matched string will be replaced and is case sensitive 
 ```javaScript

console.log("222.4".replace(".","$")); // 222$4 
console.log("222.4".replace("2","4").replace("2","5")); // 452.4

console.log("222.4".replaceAll("2","4")); // 444.4 

```


we can also do this with regular expression and in regular expression the string should be inside / /g where g stands for globla

```javaScript

const message = "Message to the world , i love world";
const newMessage = message.replace(/world/g,"India);
console.log(newMessage); // Message to the India, i love India

```

## Some basic Methods

```javaScript 

console.log("Hello".includes("H")); // true
console.log("Hello".startsWith("H")); // true
console.log("Hello".endsWith("llo")); // true


