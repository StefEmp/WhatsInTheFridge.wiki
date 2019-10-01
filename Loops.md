## Loops

* A loop is a structure in programming where the instructions are written once, but a computer can execute them multiple times
* Each execution of those instructions is called an iteration
* while loops repeat until a condition changes
* do...while loops execute once, and then repeat until a condition changes
* for loops repeat for a specified number of times
* foreach loops repeat for each item in a collection
* jump statements, like break, continue, and return are used to add additional control flow to loops

**See below for examples**:

### While Loops

```

namespace WhileLoop
{
  class Program
  {
    static void Main(string[] args)
    {
      int emails = 20;  
      while(emails > 0)
      {
        emails = emails - 1;
        Console.WriteLine(emails);
      }
          Console.WriteLine("INBOX ZERO ACHIEVED!");
        
      }
    }
  }
}
```

### Do...While Loops

```
using System;

namespace DoWhileLoop
{
  class Program
  {
    static void Main(string[] args)
    {
      bool buttonClick = true;
      
      do
      {
        PressButtonClick();
        Console.WriteLine("BLARRRRRRRRR");
      } while (!buttonClick);
Console.WriteLine("Time for a five minute break.");
    }
  }
}
```
### For Loops

```
using System;

namespace ForLoop
{
  class Program
  {
    static void Main(string[] args)
    { 
      
      for (int i = 1; i < 17; i++)
      {
        CreateTemplate(i);
      }


    }
    
    static void CreateTemplate(int week)
    {
      Console.WriteLine($"Week {week}");
      Console.WriteLine("Announcements: \n \n \n ");
      Console.WriteLine("Report Backs: \n \n \n");
      Console.WriteLine("Discussion Items: \n \n \n");
    }
    
    
  }
}
```
### For Each Loops

```
using System;

namespace ForEachLoop
{
  class Program
  {
    static void Main(string[] args)
    {
      string[] todo = { "respond to email", "make wireframe", "program feature", "fix bugs" };
      foreach (string item in todo)
      {
        CreateTodoItem(item);
        
      }

    }
    
    static void CreateTodoItem(string item)
    {
      Console.WriteLine($"[] {item}");
    }
  }
}
```
### Comparing Loops

```
using System;

namespace ComparingLoops
{
  class Program
  {
    static void Main(string[] args)
    {
      string[] websites = { "twitter", "facebook", "gmail" };
      
      foreach (string website in websites)
      { 
        Console.WriteLine(website); 
      }
    }
  }
}
```
### Jump Statements

```
using System;

namespace JumpStatements
{
  class Program
  {
    static void Main(string[] args)
    {
      bool buttonClick = false;
      int counter = 0;
      
      do
      {
        Console.WriteLine("BLARRRRR");
        counter++;
        
        if (counter == 3)
        {
          break;
        }
      } while(!buttonClick);
    }
  }
}
```