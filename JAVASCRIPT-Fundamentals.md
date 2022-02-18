. Functions Are Independent Units of Behavior
Functions are units of behavior, but the important part here is that they are independent. In other languages like Java or C#, functions must be declared inside a class. This is not the case in JavaScript.
Functions can be declared in the global scope or defined inside a module as independent units that can be reused.
2. Objects Are Dynamic Collections of Props
Objects are indeed just a collection of properties. In other languages, they are called maps, hash maps, or hash tables.
They are dynamic in the sense that, once created, properties can be added, edited, or deleted.
Below is a simple object defined using the object's literal syntax. It has two properties:
const game = {
  title : 'Settlers',
  developer: 'Ubisoft'
}
3. Objects Inherit From Other Objects
If you are coming from class-based languages like Java or C#, you may be used to classes inheriting from other classes. Again, that is not the case in JavaScript.
Objects inherit from other objects called prototypes.
As mentioned earlier, in this language, objects are collections of properties. When creating an object, it has a “hidden” property called __proto__ that keeps a reference to another object. This referenced object is called a prototype.
Below is an example of creating an empty object (an object with no properties, one may say):
const obj = {};
Even if it seems to be empty and have no properties, it has a reference to the Object.prototype object. It has the __proto__ hidden property:
obj.__proto__ === Object.prototype;
//true
On this kind of object, we can access, for example, the toString method even if we haven’t defined such a method. How is that possible?
This method is inherited from the Object.prototype. When trying to access the method, the engine first tries to find it on the current object, then it looks at the properties of its prototype.
Don’t get misled by the class keyword. It is just syntactic sugar over the prototype system trying to make the language familiar to developers coming from a class-based language.
4. Functions Are Values
Functions are values in JavaScript. Like other values, they can be assigned to variables:
const sum = function(x,y){ return x + y }
This is not something that can be done in any other language.
Like other values, functions can be passed to different functions or returned from functions. Below is an example of a function returning another function:

In the same example, we can see how the returned function from the startsWith function is sent as an argument to the filter array method.
5. Functions Can Become Closures
Functions can be defined inside other functions. The inner function can reference variables from the other functions.
What’s more, the inner function can reference variables from the outer function after the outer function has executed. Below is an example of this:

The count function has access to the x variable from the createCounter parent function even after it has been executed. count is a closure.
6. Primitives Are Treated as Objects
JavaScript gives the illusion that primitives are objects by treating them as such. The fact is that primitives are not objects. Primitives are not collections of properties.
However, we can call methods on primitives. For example, we can invoke the toUpperCase method on a string:
const upperText = 'Minecraft'.toUpperCase();
console.log(upperText);
//'MINECRAFT'
A simple text like 'Minecraft' is a primitive and has no methods. JavaScript converts it into an object using the built-in String constructor and then runs the toUpperCase method on the newly created object.
By converting primitives to wrapper objects behind the scenes, JavaScript allows you to call methods on them and thus treats them as objects.
7. JavaScript Is a Single-Threaded Language
JavaScript is single-threaded. That means only one statement is executed at a specific time.
Two functions cannot execute at the same time in the main thread.
You may have heard about options for executing functions in parallel like web workers, but workers do not share data with the main thread. They communicate only by message passing — nothing is shared.
This makes things easier to understand and we just have to pay attention to make functions run fast. A function that takes a long time to execute will make the page unresponsive.