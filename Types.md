
**num**

a number like 7.89 or 5(turned to a C# 'decimal')

example of declaration: a = 8;

example if turned to string: 8.98

**string**

a string like :hello: or :Hello, World!:(turned to a C# 'string')

example of declaration: a = :🧇:;

function to get a character from: charat(string, 0-indexed index);<br>
example:<br>
in: charat(hello, 3);<br>
out: l<br>

function to get string length: Slen(string);<br>
example:<br>
in: Slen(:hello:);<br>
out: 5<br>

function to turn it to num: ToNum(string);<br>
example:<br>
in: ToNum(:257436.88:);<br>
out: 257436.88<br>

function to find if it starts with something: StartsWith((string), (string));<br>
example;<br>
in : StartsWith(:6778:, :6:);<br>
out: true<br>

function to find if it ends with something: EndsWith((string), (string));<br>
example;<br>
in : EndsWith(:6778:, :6:);<br>
out: false<br>


**bool**

a boolean like true or false(turned to C# 'bool')

example of declaration: a = true;

example of being reversed a = !(true);

example if turned to string: TRUE

**null**

example of declaration: a = null;

example if turned to string: NULL

**Tips**

A variable can have two words as a name but be careful because then variable 6num would be mixed with variable 6 num by the interpreter.

use COLON symbol for ":" character because the Dino string would be ::: then and the interpreter wouldn't be able to parse it

SHARED FUNCTIONS:

**ToString(type)**

example: ToString(null);<br>
out: NULL<br>



