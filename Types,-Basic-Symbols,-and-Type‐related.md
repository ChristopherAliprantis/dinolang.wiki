**TYPES:**

**num**

a number like 7.89 or 5(turned to a C# 'decimal')

example of declaration: a = 8;

example if turned to string: 8.98

function to get the absolute of a num: abs(num);<br>
example:<br>
in: abs(-88898.98);<br>
out: 88898.98<br>

function to see if the number is negative: isneg(num);<br>
example:<br>
in: isneg(negnum);<br>
out: true<br>

function to see if the number is neutral: isneut(num);<br>
example:<br>
in: isneut(7);<br>
out: false<br>

function to see if number is positive: ispos(num);<br>
example:<br>
in: ispos(negnum)<br>
out: false<br>

**string**

a string like :hello: or :Hello, World!:(turned to a C# 'string')

example of declaration: a = :🧇:;

symbol to represent newline: NL<br>
example:<br>
in: print(+(:I am:, NL, NL, :the best.:));<br>
out(
I am

the best.
)

function to get a character from: charat(string, 0-indexed index);<br>
example:<br>
in: charat(hello, 3);<br>
out: l<br>

function to get string length: Slen(string);<br>
example:<br>
in: Slen(:hello:);<br>
out: 5<br>

function to find if it starts with something: StartsWith((string), (string));<br>
example:<br>
in: StartsWith(:6778:, :6:);<br>
out: true<br>

function to find if it ends with something: EndsWith((string), (string));<br>
example:<br>
in: EndsWith(:6778:, :6:);<br>
out: false<br>

function to do exclusive end-index substring: SubString(string,num, num);
example: SubString(:33dd*:, 0, 3);<br>
out: 33d<br>

function to find if the string contains a string: ContainsStr(string, string);<br>
example:<br>
in: ContainsStr(bigstring, :12egyq3:);<br>
out: true<br>

function to turn all letters lowercase: LowerStr(string);<br>
example: Lowerstr(:HELLOoo:);<br>
out: hellooo<br>

function to turn all letters capital: UpperStr(string);<br>
example: UpperStr(:happy!:);<br>
out: HAPPY!<br>

function to replace string in a string with another string: Replace(string, string, string);<br>
example: Replace(str, COLON, : :);<br>
out: this is a string<br>

function to turn a string's characters into list elements: StringToList(string);<br>
example: StringToList(:hello:);<br>
out: ```{ :h:, :e:, :l:, :l:, :o:}```

function to turn a string's characters into list elements representing its unicode number: StringToListWithNums(string);<br>
example: StringToListWithNums(:hello:);<br>
out: { 104, 101, 108, 108, 111}<br>

function to split a string's elements by a string separator and turn the segments into a list(discussed later in this document): Ssplit(string, string);<br>
example: Ssplit(:3, 4, 5:, COMMA);<br>
out: { :3:, : 4:, : 5:}<br>

function that does Ssplit but keeps the separator on the right of each item Ssplitandkeeponright(string, string);<br>
example: Ssplitandkeeponright(strnums);<br>
out: { :4,:, :6.7,:, :8,:, :9,:, COMMA}

function that does Ssplit but keeps the separator on the left of each item Ssplitandkeeponleft(string, string);<br>
example: Ssplitandkeeponleft(strnums);<br>
out: { :,4:, :,6.7:, :,8:, :,9:, COMMA}<br>

<!--

function to multiply or copy a string many times: CopyStr(string, num);
example: CopyStr(:str:, 3);<br>
out: strstrstr

-->

**dictionary**

Limited items amount of the positive limit of a 32 bit signed integer

mapped to C# ``` Dictionary<dynamic, dynamic> ```
CANNOT BE TURNED TO A STRING

function that initializes one(you can't write the items in a declaration): MakeDictionary();<br>
example: var dict = MakeDictionary();<br>
out: (an empty dictionary)

function to assign a key to a value: SetDKey(dictionary, type, type);<br>
example: SetDKey(equations, :6*7:, 42);<br>
out: the key ``` 6*7 ``` in the dictionary equations now has a value of 42<br>

function to read a key's value GetDKey(dictionary, type);<br>
example: GetDKey(emojis, :thumbs_up:);<br>
out: 👍<br>

function to remove a key: RemoveDKey(dictionary, type);<br>
example: RemoveDKey(data, :bugreport:);<br>
out: the key gets removed<br>

function to get a key while removing it: PopDKey(dictionary, type);<br> 
example: PopDKey(trees, 46);<br>
out: {:4/4/2004:, 23}<br>

function to get length of a dictionary: Dlen(dictionary);<br>
example: Dlen(stuff);<br>
out: 86<br>

function to get a value of the dictionary from index instead of key name: AtDIndex(dictionary, num);<br>
example: AtDIndex(clients, 1286);<br>
out: John Doe<br>

**bool**

a boolean like true or false(turned to C# 'bool')

example of declaration: a = true;

example of being reversed a = !(true);

example if turned to string: TRUE

**null**

it's just null(turned to C# 'null')

example of declaration: a = null;

example if turned to string: NULL

**lists**

the positive limit of a 32 bit signed integer is the limit to items

example if turned to string: 1, 2, 4, 8, 16, 32

mapped to C# ``` List<dynamic> ```

example of declaration: list = { 7, :8ate8:, 9};

function to add items: addtolist(list, type);<br>
example: addtolist(bignumbers, 3424234212423424);<br>

function to get an item at index: AtLIndex(list, num);<br>
example: AtLIndex(strings, 2);<br>
out: |--HELLO--|<br>

function to assign a value to an item at an index: AssignAtLIndex(list, num, type);<br>
example: AssignAtLIndex(mylist, 1, 6);<br>

function to remove an item at an index: RemoveAtLIndex(list, num);<br>
example: RemoveAtLIndex(mylist, 3);<br>

function to get length of the list: Llen(list);<br>
example: Llen(biglist);<br>
out: 253<br>

function to find is the list contains a specific value: Lcontains(list, type);<br>
example: Lcontains(biglist, 87987);<br>
out: false<br>


**VARIABLES:**

**basics**

a variable is at its core text assinged to a value. you can assign to a value<br>
like doing this:

bignum = 12332234322;

will assign the word bignum to the number 12332234322<br>
so now when every you type bignum as a value, it uses 12332234322 as the value
if you do bignum = biggernum;, then the variable is copying the data instead of pointing to it.

**values**

a value is a variable that can only be assigned once

to assign one, the value has to start with (R!)

example:

bigconstant = (R!)23434253245377;

**OTHER:**

**tips/warnings**

A variable can have two words as a name but be careful because then variable 6num would be mixed with variable 6 num by the interpreter.

Dino uses scoping so if you wanna use a variable outside of a loop, declare it outside of a loop so it doesn't get erased from memory

**symbols**

use COLON symbol for ":" character because the Dino string would be ::: then and the interpreter wouldn't be able to parse it

use COMMA symbol for commas if you put a comma as an input and Dino thinks you put more parameters then required

use BLANK symbol for empty strings, it's more readable than str = ::; 

use SC symbol for ";"

use PI symbol to get Π but the value is exactly 3.1415926535897932384626433833

<!-- use DV symbol to get the version of Dino, it is a string and is just the number, so the value would be :2.1:(2.1 in a string) if you are using 2.1 -->

**shared functions**

**ToString(type)**

example: ToString(null);<br>
out: NULL<br>

**ToNum(type)**

example: ToNum(false);<br>
out: 0<br>

**GetType(type)**

example: GetType(:test string:);<br>
out: string<br>

**CheckType(string, type);**

example: CheckType(:num:, :45:);<br>
out: FALSE

