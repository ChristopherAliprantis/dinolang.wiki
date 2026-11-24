**Exit(num);**

exits program with the parameter as exit code

**L:(Line)**

marks the line as debug, meaning when Derr(string, string); throws an error,<br>
it checks DLine(value, that you can also read) for the marked line, and uses it. 

**Derr(string, string);**

prints: "(parameter1), Line (DLine) (parameter2)<br>
and exits the program

**Run(string);**

runs the exact Dino code you put in the string, made so instead of having a lot of conditional branching you can just swap strings and ifs to find<br>
strings and then call a command from the function, or something like that<br>

Note: the code starts in root

**DeleteVar(string);**

deletes the exact variable mentioned in the parameter