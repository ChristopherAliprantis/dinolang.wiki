**Text Input:**

**ReadLine();**

example:<br>
printnnl(+(:enter something:, COLON, : :));<br>
in = ReadLine();<br>
print(+(:you entered :, in));<br>

**ReadKey(bool);**

it returns the string of the key you entered<br>
(enter key returns NL)

true parameter hides keys pressed, while false does opposite

the boolean parameter represents hiding the entered key<br>
false, the key you enter is shown<br>
true, the key you enter is hid<br>

**ReadLineP();**

it's ReadLine(); but it hides the input<br>
like entering a password in a cli.<br>
so it's called ReadLineP, Read Line Password.<br>

**ReadKeyAscii(bool);**

it's ReadKey(bool); but it returns an ascii value<br>
it is ment for stuff like detecting arrow keys, but can detect normal capital and lowercase letters.

true parameter hides keys pressed, while false does opposite


**File Input:**

**GetContent(string);**

returns the contents of the path in the parameter,<br>

if the path's item is a folder, it will return a list of the contents of the folder as paths

if the path's item is a file, it will return the contents of the file as a string(with NLs)

**GetAppDataPath();**

returns the path to the user's AppData folder(the parent folder of Roaming, LocalLow, and Local).

**GetItemName(string);**

returns the name of the item

two examples:

GetItemName(appdatafolderpath);
out: :AppdataFolder:

GetItemName(configf);
out: :Configuration.xml:

<!--

**GetItemSize(string)**

returns size of the Item in bytes

example:
```

cpath = +(:C:, COLON, :\:);


csize = GetItemSize(cpath);

print(csize);

```
output:
```
219580203008.0
```


-->

<!--

**File Structs**

A file structure is meant as a way to organize a file via struct instead of having to store properties of a file in different variables

how to make: MakeFileStruct(string);
in: properties = MakeFileStruct(Ppath);
out: a new structure with Path and Name properties filled in

PROPERTIES:

Path      : String 
Name      : String
Optional  : Struct

OPTIONAL STRUCT:

this is accessed by the property, "Optional"
its properties are Content, Type, and Size
these are optional to fill in as name suggests and you have to fill in them yourself

NOTES:

also there are no wrapper functions, so you if you want to like Change contents of the file you do like WriteToFile(f.Path, fnewcontent);

that's why its semi oop it is a semi object oriented wrapper but not full oop, because there are no functions that just take the structure and do whatever the function is supposed to do like change the file(which you could already do if you called the MakeFileStruct function again) or erase contents, you need to insert the properties into the file functions I already made b, because File structures are designed to help with managing files in dino not replace path based file functions with structure based ones, also you could make functions to do what I'm describing but idc about that, and secondly it is semi oop because Dino structs are pretty much identical to Structures in C(which are not full OOP, but it is semi OOP) just you can't imitate a class from like C# or C++ by putting a function pointer because Dino doesn't have pointers but C does. 


-->