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

<!-- 

**GetItemName(path);

returns the name of the item

to examples:

GetItemName(appdatafolder);
out: :Appdata:

GetItemName(configf);
out: :Configuration.xml:

-->