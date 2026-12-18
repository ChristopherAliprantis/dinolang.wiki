**Declaration:**

``` 
#struct person;

   age; //declaring fields;
   gender;
   ethnicity;
   children;

#endstruct;

``` 

**Usage:**

```

p = NewStruct(:person:); // use NewStruct(string) to make a new instance of a structure;
p.age = 45;
p.gender = :male:;
p.ethnicity = :british:;
p.children = { :Charles:, :Emma: };

```
**Notes:**

structures can only be declared in root 

they can be turned to string via ToString(type); but only if on a function you put t as a flag which will make that function be called when the ToString function is given an instance of the latest structure you had declared as of writing the function. Also it does same thing for print statements so it will call the binded function 

you cannot add functions to a structure if you want a more object oriented feel then literally name your function Struct.Function or something

you cannot turn structures into a string using printing or the ToString(type); method

**Other stuff:**

**StructToDictionary(struct);**

Takes a structure and turns it into a dictionary