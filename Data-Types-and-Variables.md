## Data Types and Variables

There are a large number of data types. Some basic types, set out by Code Academy are below:

![Data Types](https://i.imgur.com/XwBRuOS.png)

All variables must be defined by their data type. For example, lets say we have a function that is going to output a string. Lets call the function 'Panda'. You will need to write: string panda = "Panda"; 

To see an example of data types, look at the following code:

 ```using System;

namespace Form
{
  class Program
  {
    static void Main(string[] args)
    {
      string name = "Shadow";
      Console.WriteLine(name);
      string breed = "Golden Retriever";
      Console.WriteLine(breed);
  		int age = 5;
      Console.WriteLine(age);
      double weight = 65.22;
      Console.WriteLine(weight);
      bool spayed = true;
      Console.WriteLine(spayed);
      
    }
  }
}
 ```
This will output the following:

![Data Types](https://i.imgur.com/cMQ70YD.png)