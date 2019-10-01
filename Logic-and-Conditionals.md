## Logic and Conditionals

## Logic and Logic Operations

Computers are constantly checking the state of something. Is this program running or not? Does this variable exist or not? Is this value equal to that value?

These yes or no questions demonstrate that a number of binaries —a relationship between two entities—exist. Computer programs essentially function off of binaries: true and false, yes and no, ones and zeroes, on and off.

Distinguishing between binaries is the foundation of Boolean logic. Boolean logic is based on the idea that all values are either true or false. Logic is important to computer science because it is an early attempt at translating the human capacity for reason to computers. If a computer can use logic to reason about certain situations, it can use that rationale to make decisions.

In the following example, we can see how booleans can be used in tandem:

```
using System;

namespace LogicalOperators
{
  class Program
  {
    static void Main(string[] args)
    {
      bool beach = true;
      bool hiking = false;
      bool city = true;
bool yourNeeds = (beach && city);
      bool friendNeeds = (beach && hiking);
bool tripDecision = (yourNeeds && friendNeeds);
    }
  }
}
```

## Conditionals Statements

The order that computer programs execute a set of instructions is known as control flow. We can use different control structures to alter the flow of our program. Control structures let us handle different situations that might arise and make our programs more flexible. In C#, these type of statements are known as conditional or selection statements.

Boolean logic and conditional statements go hand in hand. A computer will determine if a condition is true or false and execute a set of instructions accordingly.

### If and Else Statements

Similar to most other languages If and Else statements can be used, see below for an example:

```
using System;

namespace IfElseStatement
{
  class Program
  {
    static void Main(string[] args)
    {
      int people = 12;
      string weather = "bad";

      if (people <= 10 && weather == "nice"){
      Console.WriteLine("SaladMart");
      }
      else {
        Console.WriteLine("Soup N Sandwich");
      }
      }
    }
  }
}
```

### Else If Statements

You can also use Else If statements, another example has been given below:

```
using System;

namespace ElseIfStatement
{
  class Program
  {
    static void Main(string[] args)
    {
      int guests = 6;
if (guests == 6) {
  Console.WriteLine("Catan");
  }
      else if (guests == 3) {
        Console.WriteLine("Innovation");
      }
      else if (guests == 0) {
        Console.WriteLine("Solitaire");
      }
      }
}
      


    }
  }
}
```

### Switch Statements

Using multiple else if statements can get unwieldy pretty quickly. Imagine writing an else if statement for every possible number of guests. And you invited 20 people. You have to write a lot of repetitive code, which is hard to read and prone to errors.

If it’s necessary to evaluate several conditions with their own unique output, a switch statement is the way to go. Switch statements allow for compact control flow structures by evaluating a single expression and executing code blocks based on a matched case.

See below for an example:

```
using System;

namespace SwitchStatement
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("Pick a Genre!");
string genre = Console.ReadLine();
switch(genre) {
  case "Drama":
    Console.WriteLine("Citizen Kane");
    break;
  case "Comedy":
    Console.WriteLine("Duck Soup");
    break;
  case "Adventure":
    Console.WriteLine("King Kong");
    break;
  case "Horror":
    Console.WriteLine("Psycho");
    break;
  case "Science Fiction":
    Console.WriteLine("2001: A Space Odyssey");
    break;
  default:
    Console.WriteLine("No movie found");
    break;
      
}
    }
  }
}
```

### Turnary Operators

The ternary operator allows for a compact syntax in the case of binary decisions. Like an if...else statement, it evaluates a single condition and executes one expression if the condition is true and the second expression otherwise.

See below for an example:

```
using System;

namespace TernaryOperator
{
  class Program
  {
    static void Main(string[] args)
    {
      int pepperLength = 4;
string message = (pepperLength >= 3.5) ? "ready!" : "wait a little longer";
Console.WriteLine(message)
    }
  }
}
```