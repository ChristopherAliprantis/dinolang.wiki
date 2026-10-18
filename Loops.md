**Declaration**

#loop ((amount of times you want it to go(this is 0-indexed and stored as a long in C#))); <!-- change to ulong--> or #loop ((boolean value(goes until the value is false)));

**Ending**

#endloop;

**NOTES**

a loop cannot go in a loop you can fix this by making a function and putting the loop in it then calling the function from the loop<br>
loops can go in functions<br>
loops can go in ifs<br>
loops can go outside of functions<br>
you manually have to increment and make a variable to track the index of the loop<br>
loops can call function-specfic commands(even with a structure like function-loop-if-if-loop-if-if-if-loop that last loop can still return something)<br>

**Loop-Specific commands(you can now use them in ifs as long if the if is in a loop)**

continue;, goes to the next iteration

break;, stops the loop

**Example**

CODE(this is a fibonacci program using loops):
```

count = 10;
zeroaddedin = 1;
count = +(count, zeroaddedin);
now = 0;
last = 1;
temp = 0;
#loop (count);
    printnnl(now);
    print(:,:);
    temp = now;
    now = +(now, last);
    last = temp;
#endloop;

```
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
55.0,