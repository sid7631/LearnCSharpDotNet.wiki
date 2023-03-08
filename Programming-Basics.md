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

