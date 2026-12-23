**Basics:**

**Print**

print(func());

**Assign Var To**

var = func();

**Declare**

#func func();

NOTE: if you have parameters don't name them the same name as a Value

NOTE: the parameter that had a variable in it's spot for data putting in the function calling line is a pointer to variable unless it's a num or string

**Return**

return(:Hello, World:);

returns can be empty

**exiting without returning(technically it's returning null)**

ve;

**End**

#endfunc;

**Example**

```
#func str5();
   return(:5:);
#endfunc;

print(str5());
```
output:

5

**Example With Parameters**

NOTE: the max amount of parameters is the positive limit of a signed 32 bit integer

```
#func prwnl(in);
    print(in);
    print();
    return();
#endfunc;

prwnl(:this has a newline:);
```
output
(

this has a newline


)

**Flags:**

are case insensitive


**a**

makes the function a command function,<br>
meaning it does not require return statement and cannot be assigned to a value<br>

**d**

assigns DLine(a value mentioned in Program Stuff section)<br>
to the line that called the function<br>

example use in function declaration:<br>
#func stringmult(str)ad;<br>

**t**

look at the structs section, in the notes section
<!--
**i**

if you enter the i flag you can only define one parameter in declaration.

but the user can enter as many things(as long as the amount of them isn't more than a signed 32 bit integer's positive limit)
and to access these parameters you use the name of the one parameter you entered in declaration,
just it is a list of all the things the user entered

technically you could do multiple parameters if you made the values(s) at the end of the list a separate thing, but yeah

example:
```

#func Addbutwithadifferentname(p)i;
    added = 0;
    i = 0;
    #loop(Llen(p));
        new = AtLIndex(p, i);
        added = +(added, new);
        i = +(i, 1);
    #endloop;
    return(added);
#endfunc;



a = Addbutwithadifferentname(5532534, 523, 6, 8898, 343523532543);
print(a);

```
output:

343529074504.0
-->

(notice flags go after parenthesis in any order)

