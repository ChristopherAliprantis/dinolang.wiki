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

count = 10;
now = 0;
last = 1;
temp = 0;
#loop (count, i);
    printnnl(now);
    print(:,:);
    temp = now;
    now = +(now, last);
    last = temp;
#endloop;

OUTPUT:

0,
1.0,
1.0,
2.0,
3.0,
5.0,
8.0,
13.0,
21.0,
34.0,