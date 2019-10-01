## Arrays

### Creating an Array in C#

Arrays are created as you create the data type. For example a string array would start **string[]**.

Below is an example of an array holding number ratings for songs, the array is called int[] ratings = { 1, 2, 3, 4, 5 };

```
using System;

namespace BuildingArrays
{
  class Program
  {
    static void Main(string[] args)
    {
        
    }
    summerStrut = new string[] { "Juice", "Missing U", "Raspberry Beret", "New York Groove", "Make Me Feel", "Rebel Rebel", "Despacito", "Los Angeles" };
    int[] ratings = { 1, 2, 3, 4, 5 };
      
  }
}
```

### Array Length

Array Length can be set and used to determine whether an array has been properly filled by a user, see below on how you can create messages to tell a user they have input into an array correctly or not:

```
using System;

namespace ArrayLength
{
  class Program
  {
    static void Main(string[] args)
    {
      string[] summerStrut;

      summerStrut = new string[] { "Juice", "Missing U", "Raspberry Beret", "New York Groove", "Make Me Feel", "Rebel Rebel", "Despacito", "Los Angeles" };
if (summerStrut.Length == 8)
	{
   Console.WriteLine("summerStrut Playlist is ready to go!");
  } 
      else if (summerStrut.Length > 8)
      	{
         Console.WriteLine("Too many songs!");
 			  } 
      else 
      	{
         Console.WriteLine("Add some songs!");
 			  } 
    }
  }
}
```
### Parameters and accessing arrays

Similar to previous functions we have looked at, you can use parameters alongside arrays, as well as accessing elements within an array, see below for an example:

```
using System;

namespace AccessingArrays
{
  class Program
  {
    static void Main(string[] args)
    {     
      string[] summerStrut;
      
      summerStrut = new string[] { "Juice", "Missing U", "Raspberry Beret", "New York Groove", "Make Me Feel", "Rebel Rebel", "Despacito", "Los Angeles" };
      
      int[] ratings = { 5, 4, 4, 3, 3, 5, 5, 4 };
      
      Console.WriteLine($"You rated the song {summerStrut[1]} {ratings[1]} stars.");
      
```

### Editing arrays

You can access and edit arrays by referencing elements within an array. This means you can swap for example a string within an array with a new string, see below for an example:

```
namespace EditingArrays
{
  class Program
  {
    static void Main(string[] args)
    {     
      string[] summerStrut;
      
      summerStrut = new string[] { "Juice", "Missing U", "Raspberry Beret", "New York Groove", "Make Me Feel", "Rebel Rebel", "Despacito", "Los Angeles" };
      
      int[] ratings = { 5, 4, 4, 3, 3, 5, 5, 4 };
      summerStrut[7] = "I Like It";
      ratings[7] = 1;
    }
  }
}
```

### Built in Methods

There are also built in methods you can use with arrays such as Array.Sort() to order an array in alphabetical or numerical order. You can also use Array.IndexOf to find specific elements of an array.
See the example below:

```
using System;

namespace BuiltInMethods
{
  class Program
  {
    static void Main(string[] args)
    {     
      string[] summerStrut;
      
      summerStrut = new string[] { "Juice", "Missing U", "Raspberry Beret", "New York Groove", "Make Me Feel", "Rebel Rebel", "Despacito", "Los Angeles" };
      
      int[] ratings = { 5, 4, 4, 3, 3, 5, 5, 4 };
      
      int threeRating = Array.IndexOf(ratings, 3);
      Console.WriteLine($"Song number {threeRating + 1} is rated three stars.");
      
      string findName = Array.Find(summerStrut, song => song.Length > 10);
      
      Console.WriteLine($"The first song that has more than 10 characters in the title is {findName}.");
      
      Array.Sort(summerStrut);
      string firstSong = summerStrut[0];
      string lastSong = summerStrut[7];
      Console.WriteLine($"The first song in the playlist is now {firstSong}.");
      Console.WriteLine($"The last song in the playlist is now {lastSong}.");

    }
  }
}
```