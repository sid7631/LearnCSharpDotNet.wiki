### Structure of C# Programming

<pre>
using System;
class FirstProgram
{
    static void Main()
    {
        Console.WriteLine("Hello, World!");
        
        {
            Console.WriteLine("Code inside a block");
            {
                Console.WriteLine("Code inside an enlosed block");
            }
        }
    }
}
</pre>

### The Main Methods
Any .NET program must have a Main() method, unless it’s a class library that’s consumed by other applications. All executable programs have a Main() method that serves as the application’s entry point.


### Case sensitivity
C# is case-sensitive. This means that depending on the character case, the same names can represent different classes, methods, and variables.


### Data Types

#### Primitive Data Types
<html>
<body>

Data Type | Description
-- | --
bool | Can either be true or false
int | A whole number (4, 42, 70) represented by four bytes of memory.
byte | This is also a whole number, but because it’s represented by only one byte of memory, it can only hold values from zero to 255. Unlike int, it can’t hold negative values.
long | This is a whole number represented by eight bytes of memory. To create a literal of the long type, add an appropriate suffix at the end of the number: 30L.
float | A single-precision floating-point number that can have values ranging from -3.4 ×× 1038 to 3.4 ×× 1038. This uses four bytes of memory. Literal: 17.5f.
double | This is a double-precision floating-point number that uses eight bytes of memory. All real number literals (23.27, 78.9) are of the double type by default.
decimal | A 16 byte decimal number. Literal: 1009.621m.
char | This represents a single Unicode character and uses two bytes of memory. A char literal comes between (single quotes) '' ('l', '2', 'g')
string | This stores a series of Unicode characters. The amount of memory used depends on the length of the string. String literals are enclosed in double quotes ("I am a string literal.")
object | This is the base type in .NET. All types are derived from this object type. On 32-bit operating systems, it weighs four bytes, while on 64-bit systems, it’s eight bytes.

</body>
</html>

#### Arrays
An array is like a container that holds a fixed number of elements of some type. An array declaration is similar to a variable declaration, except that we put square brackets ([]) after the type:

`string[] students;`   
After defining an array variable, we can create an array object and assign it to the variable:

`string[] students = new string[10];`

#### Common Type System
Note that the type system is the same for all languages of the .NET family because it’s common across the languages. The so-called Common Type System (CTS) enables language interoperability in .NET. When we create a System.String object in C#, it’s essentially the same System.String object in Visual Basic and F#, although different aliases could exist in different languages.

For example, string in C# is an alias for the System.String type, while int is an alias for System.Int32. Therefore, when we do something like this:

`int myAge = 25;`    
`System.Int32 yourAge = 30;`


### Console I/O

We’ve already worked with console input and output and written several statements that print to the console. This lesson provides several exercises for us to consolidate this knowledge.

There are essentially two methods that are most important if we need to output to the console:

The Console.Write() method prints to the console and keeps the cursor on the same line.
The Console.WriteLine() method prints to the console and moves the cursor to the next line.

<pre>
using System;

class Program
{
    static void Main()
    {
        // Because the cursor stays on the same line, 
        // we have the text printed on the same line
        Console.Write("Hello");
        Console.Write("World");
    }
}
</pre>

The primary disadvantage of Console.ReadLine() is that it reads the information and always returns a string object. Therefore, we can only assign it to a variable of the string type by default.

What if we want to obtain the input of other types, like integers and decimals? .NET provides several methods that allow a programmer to convert a value of one type to a value of another type. We can obtain 5 (an int literal) from “5”(a string), for example.

The Convert class has many methods to implement such conversions:

The Convert.ToInt32() method converts to int.
The Convert.ToDateTime() method converts to DateTime.
The Convert.ToBoolean() method converts to bool.
With the help of these methods, we can create an integer variable and store numeric input there.

<pre>
using System;

class Program
{
    static void Main()
    {
        string ageString = Console.ReadLine();
        int age = Convert.ToInt32(ageString);
        Console.WriteLine($"I am {age} years old");
    }
}
</pre>


### Methods

#### Create Methods
A variable is a named area of memory that holds a value of some type. The methods are similar, but instead of holding a value, methods are named blocks of instructions.

The basic syntax for creating a method is as follows:  
<pre>
[modifiers] return_type method_name([parameters])
{
    // Method body
}
</pre>

We’ve already addressed methods. Apart from the WriteLine() method of the Console class we’ve been using to print to the console, we’ve created one method that’s mandatory in all .NET programs:    
`static void Main(string[] args)
{
}`

The static keyword is a modifier, void is the return type, Main is the name of the method, and args is a parameter of type, string[] (an array of string objects).   

Example of a method:    
<pre>
using System;

namespace Methods
{
    class Program
    {
        static void Main(string[] args)
        {
            PrintAge(-1);
        }

        static void PrintAge(int age)
        {
            if (age < 0)
            {
                return;
            }

            Console.WriteLine($"Your age is {age}.");
        }
    }
}
</pre>


### Variable Scope

There are various scope levels:

* Class scope. Variables declared on the class level can be accessed from any method of this class.
* Method scope. Variables declared within a method are accessible only within this method.
* Block scope. Like variables within a method, block-level variables are local to their scope and can’t be accessed from an outside context.


[[https://github.com/sid7631/LearnCSharpDotNet/blob/wiki/resources/variable-scope.png|alt=variable scope]]

### Enumerations

In addition to primitive data types, it’s possible to create enumerations in C#. An enumeration represents a collection of logically related constants.

For example, we want our method to accept a day of the week as a parameter. We have several options:

* We could accept a string value (like "Monday")
* We could accept an integer that represents the day of the week (like 2)
* We could use enumerations

<pre>
enum DayOfWeek : short
{
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday,
    Sunday
}
</pre>

Each element of the enumeration is assigned an integer value, with the first element valued at 0, the second element 1, and so on.

We can specify the elements’ values by indicating the first value:
<pre>
enum DayOfWeek : short
{
    Monday = 1,
    Tuesday, // 2
    Wednesday, // 3
    Thursday, // 4
    Friday, // 5
    Saturday, // 6
    Sunday // 7
}
</pre>
We can also specify the values of all constants:
<pre>
enum YearCount
{
    Year = 1,
    Decade = 10,
    Century = 100,
    Millenium = 1000
}
</pre>
It’s possible for two constants to have the same underlying value. It’s also possible to assign the value of one constant to another:
<pre>
enum MusicGenre
{
    Classic = 1,
    Rock = 2,
    Alternative = 2,
    Old = Classic // Old = 1
}
</pre>

Example:    

<pre>
using System;

namespace Enumerations
{
    enum DayOfWeek : short
    {
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday,
        Sunday
    }

    class Program
    {
        static void Main()
        {
            DayOfWeek currentDay = DayOfWeek.Wednesday;

            Console.WriteLine($"Today is {(int)currentDay}");
        }
    }
}
</pre>

### Tuples
A tuple is a set of values enclosed in parentheses:    
`(int, int) someTuple = (4, 2);`    
`var someTuple = (4, 2);`

<pre>
using System;

namespace Tuples
{
    class Program
    {
        static void Main()
        {
            // We can create tuples by explicitly declaring the type
            (int, int, string) someTuple = (5, 7, "string");

            // Or we can use the var keyword to make our lives easier
            var someOtherTuple = (7, 2, "string");

            Console.WriteLine(someTuple.Item1);
            Console.WriteLine(someTuple.Item2);

            // Item3 field now exists because our tuple holds three values
            Console.WriteLine(someTuple.Item3);
            Console.WriteLine(someOtherTuple.Item3);
        }
    }
}
</pre>

Tuple values have this naming by default, but we can also give names to our values explicitly:
<pre>
using System;

namespace Tuples
{
    class Program
    {
        static void Main()
        {
            // Using custom names for the tuple fields
            var someTuple = (Name: "Aidil", Age:25);

            // We can no longer use Item1 and Item2
            Console.WriteLine($"{someTuple.Name} is {someTuple.Age} years old.");
        }
    }
}
</pre>

It’s possible to create a tuple without creating a variable for it, instead creating separate variables for its fields:    
`var (name, age) = ("Aidil", 25);`

 We can create methods that accept a tuple as a parameter:
<pre>
using System;

namespace Tuples
{
    class Program
    {
        static void Main()
        {
            PrintTuple((2, 6));
        }

        // This method accepts a tuple as a parameter
        static void PrintTuple((int, int) tuple)
        {
            Console.WriteLine(tuple.Item1);
            Console.WriteLine(tuple.Item2);
        }
    }
}
</pre>

