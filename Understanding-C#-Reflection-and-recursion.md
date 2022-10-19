## Exercise to understand reflection and recursion

### A) Code preparation
1. Create 2 classes, named e.g. FirstClass and SecondClass
1. Add a few public and private properties to both classes, of simple ["primitive" types](https://learn.microsoft.com/en-us/dotnet/api/system.type.isprimitive?view=net-6.0) like int, double etc., and string. The properties should have public get and set. You can use [Auto-implemented properties](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/auto-implemented-properties) for short, or write them ["the classical way"](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties) if you prefer. Make sure you understand there is no difference.
1. Add a public property to the FirstClass class that is of type SecondClass.
### B) Now try out some of the methods that you will need to use in the recursive function. 
_This will not need to be in the final method, it's just for you to start understanding what you will need in the recursive function at point C). Put the following in the Main function of your program._
1. Instantiate an object of type FirstClass.
1. Set some values to the properties of the object. If you've used auto-implemented properties above, you can simply set some [default values](https://stackoverflow.com/a/40754/3873799) to them.
1. Try getting the properties of this object via reflection. You should get a list of PropertyInfos. It is key that you understand the [difference between an object and a type](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/) and what the C# function GetType() does.
Using reflection, try getting the value of the properties from the previous point.
### C) Then for the recursive function:
* Write a function that takes an input object and returns the list of all of its properties and properties of its properties as a List<PropertyInfo>.
* The function should use recursion.