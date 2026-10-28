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
p.children = { :Charles:, :Emily: };

```
**Notes:**

structures can only be declared in root 

they can be turned to string via ToString(type); if on a function, reglardless of name you put a flag like t(:person:), inside the t you put the name of structure stored as a string

you cannot add functions to a structure if you want a more object oriented feel then literally name your function Struct.Function or something

you cannot turn structures into a string using printing or the ToString(type); method

**Other stuff:**

**StructToDictionary(struct);**

Takes a structure and turns it into a dictionary