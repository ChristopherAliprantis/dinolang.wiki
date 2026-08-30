
**Print Functions:**

"print(string);", a method that prints text to terminal, then adds a newline to text 
"printnnl(string);", "print(string);" but it doesn't add a newline to the text
"printC(string, num, num, num);", "print(string);" but the new 2nd, 3rd, and 4th parameters represent an rgb combination for color
"printnnlC(string, num, num, num);", "printC(string,num,num,num)" but it is for "printnnl(string);"

**Printing variables**

example: print(a);

**Printing Nums**

example: print(7.2);

**Printing Strings**

example: print(:Hello, World!:);

NOTE: \n or other newline ways do not work but print(); does do a newline<br>
NOTE: when printing they turn values to strings, check the Types section to see how types are when turned to string

**Color related:**

**setBGColor(num, num, num);**

to set the background color of text if you put -1, -1, -1 as parameters it will reset to the terminal's default background, but else it excepts<br>
normal rgb values 0-255

**External calls:**

**PowershellCall(string);**

example: PowershellCall(:echo h:);

NOTE: it calls Windows Powershell, not the new cross platform one, also the errors get printed last

**File operations:**

**WriteToFile(string, string);**

overrides the contents of the file with parameter 1 as the path<br>
and parameter 2 as the content

to add content to the file, just have a string of the old content + your new content and write that to the file

**CreateFile(string, string);**

creates a file with paramter 1 as path<br>
and parameter 2 as name<br>

**CreateFolder(string, string);**

it's the same as CreateFile(string, string); but it creates a folder instead of a file

**DeleteItem(string);**

deletes the file or folder at the path in the parameter<br>
it will delete recursively if it's a folder

<!--
**JSON operations**

**JSONSerialize(type);**

serializes the type you give it into an output of JSON

-->