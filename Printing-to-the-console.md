## Printing to the Console

You can print to the console using Console.WriteLine(); 
See below for an example:

 ```using System;

 namespace HelloWorld
 {
   class Program
   {
     static void Main()
     {
       Console.WriteLine("I am alive!");    
      }
   }
 }
```

You can also use Console.ReadLine();
This allows a user to input a string, which can then be used and interpreted by a function. See below for an example:
```
using System;

namespace FavouriteNumber
{
  class Program
  {
    static void Main(string[] args)
    {
      // Ask user for fave number
      Console.Write("Enter your favourite number!: ");

      // Turn that answer into an int
      
      // Attempt 1: use implicit conversion
      // int faveNumber = Console.ReadLine();
      
      // Attempt 2: use explicit conversion
      // int faveNumber = (int)Console.ReadLine();
      
      // Attempt 3: use Convert method
      int faveNumber = Convert.ToInt32(Console.ReadLine());
    }
  }
}
```