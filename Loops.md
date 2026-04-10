**Declaration**

#loop ((variable that the 0-indexed loop count is), (times it loops(the value in this just has to return a num type)))

**Ending**

#endloop;

**NOTES**

a loop cannot go in a loop you can fix this by making a function and putting the loop in it then calling the function from the loop
loops can go in functions

**Example**

NOTE: add a tab or 4 spaces in the code of the loop, the example doesn't have this because of github's markdown renderer

CODE(this is a fibonacci program using loops):

count = 10;<br>
now = 0;<br>
last = 1;<br>
temp = 0;<br>
#loop (count, i);<br>
    printnnl(now);<br>
    print(:,:);<br>
    temp = now;<br>
    now = +(now, last);<br>
    last = temp;<br>
#endloop;<br>

OUTPUT:

0,<br>
1.0,<br>
1.0,<br>
2.0,<br>
3.0,<br>
5.0,<br>
8.0,<br>
13.0,<br>
21.0,<br>
34.0,<br>