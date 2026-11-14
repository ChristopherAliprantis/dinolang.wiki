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

<!--

**exiting without returning(technically it's returning null)**

ve;

-->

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

<!-- are case insensitive -->


**a**

makes the function a command function,<br>
meaning it does not require return statement and cannot be assigned to a value<br>

**d**

assigns DLine(a value mentioned in Program Stuff section)<br>
to the line that called the function<br>

example use in function declaration:<br>
#func stringmult(str)ad;<br>

<!--
**t**

look at the structs section in the notes section

-->

(notice flags go after parenthesis in any order)

