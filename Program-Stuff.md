**Exit(num);**

exits program with the parameter as exit code

**Line(num);**

returns the the string of the statement's line's index - parameter 1<br>
remember:<br>
executed lines,<br>
lines that have been executed(the line is added to the collection of lines before it is executed)<br>
so for an if statement it would have its lines pass the parser 2 times: defining the if and running the code in it

**Derr(string, bool);**

prints: "(parameter1), (line before line where the function was called)"(it prints no newline added to end if the second parameter equals true)<br>
and does Exit(1);<br>