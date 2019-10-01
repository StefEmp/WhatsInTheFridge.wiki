## Methods

### Calling a Method

Methods can be called in the **Main** function. Some methods already exist within C#, such as **Math.Min**. We can also use methods such as **x.Substring** to focus on elements within a string, see below for an example:

```
using System;

namespace CallAMethod
{
  class Program
  {
    static void Main(string[] args)
    {
      string msg = "Yabba dabba doo!";
      
      Math.Min(3, 5);
      
      Console.WriteLine(msg);
      
      msg.Substring(0, 1);
    }
  }
}
```

## Capture Outputs

You can also capture outputs, such as a section of a string, for example, in the following example we capture the last name of the creator of C# using the functions **IndexOf** and **x.Substring**:

```


namespace CaptureOutput
{
  class Program
  {
    static void Main(string[] args)
    {
      string designer = "Anders Hejlsberg";
      
      int indexOfSpace = designer.IndexOf(" ");
      
      string secondName = designer.Substring(indexOfSpace);
      
      Console.WriteLine(secondName);
    }
  }
}
```

### Defining a Method

We define methods outside of the **Main** function. This is because the **Main** function is not allowed to return values. It should only call functions. See below for an example of defining a method, then calling the function via the **Main** function.

```
using System;

namespace DefineAMethod
{
  class Program
  {
    static void Main(string[] args)
    {
      VisitPlanets();
    }
    static void VisitPlanets()
    {
      Console.WriteLine("You visited many new planets...");
    }
  }
}
```

### Defining Parameters

You can define parameters within C#. This is useful when the parameters will change, based on which functions and their values you wish to process via the **Main** function. Parameters can be called by using {}. An example of this is below:

```
using System;

namespace DefineParameters
{
  class Program
  {
    static void Main(string[] args)
    {
      VisitPlanets(3);
        VisitPlanets(1);
        VisitPlanets(2);
    }
    
    static void VisitPlanets(int numberOfPlanets)
    {
      Console.WriteLine($"You visited {numberOfPlanets} new planets...");
    }
  }
}
```
### Optimal Parameters

To make our functions even more flexible, we can make certain parameters optional. If someone calls your method without all the parameters, the method will assign a default value to those missing parameters.

All you have to do is use the equals sign (=) when defining the method. See the example below:

```
using System;

namespace OptionalParameters
{
  class Program
  {
    static void Main(string[] args)
    {
      VisitPlanets(3);
      VisitPlanets(4);
      VisitPlanets(5);
      VisitPlanets();
    }
    
    static void VisitPlanets(int numberOfPlanets = 0)
    {
      Console.WriteLine($"You visited {numberOfPlanets} new planets...");
    }
  }
}
```
### Method Overloading

Say you want to use Math.Round(), a built-in method. You go to the Microsoft documentation to learn how to use it, and find at least 8 different versions! They all have the same name: Math.Round().

What’s happening here is called method overloading, and each “version” is called an overload. Though they have the same name, the overloads are different because they have either (i) different parameter types or (ii) different number of parameters. This is useful if you want the same method to have different behavior based on its inputs.

Let’s examine this concept with these two overloads: Math.Round(Double, Int32) and Math.Round(Double).

The first overload, Math.Round(Double, Int32), rounds the double to the int‘s number of decimal points.
The second, Math.Round(Double), rounds the double to the nearest integer.
In C#, when we say that the methods are “different”, we are really talking about their method signatures, which is the method’s name and parameter types in order.

For example, both methods above are named Round(), but one has Double and Int32 parameters, and the other has a Double parameter.

For an example of using Method Overloading see below:

```
using System;

namespace MethodOverloading
{
  class Program
  {
    static void Main(string[] args)
    {
			NamePets("Laika", "Albert");
      NamePets("Mango", "Puddy", "Bucket");
      NamePets();
    }
    static void NamePets(string pet1, string pet2)
    {
      Console.WriteLine($"Your pets {pet1} and {pet2} will be joining your voyage across space");
    }
    static void NamePets(string pet1, string pet2, string pet3)
    {
      Console.WriteLine($"Your pets {pet1}, {pet2} amd {pet3} will be 					joining your voyage across space!");
    }
    static void NamePets()
    {
      Console.WriteLine("Aw, you have no spacefaring pets :(");
    }
  }
}
```
### Using Out

* The out parameter must have the out keyword and its expected type
* The out parameter must be set to a value before the method ends

```
using System;

namespace UsingOut
{
  class Program
  {
    static void Main(string[] args)
    {
      Whisper(statement, out bool);
    }   
    static string Whisper(string phrase, out bool wasWhisperCalled)
    {
  	string statement = "GARRRR";
    statement.ToLower();
    out bool true;
      
     
    }
	}
}
```
