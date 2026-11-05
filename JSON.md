<!-- **BASICS:** -->

**JSONDeserialize(string);**

Deserializes the json and returns its type

**JSONSerialize(type);**

serializes the type you give it into an output of JSON

<!-- 
**JSON Operations with Structures:**

just use the StructToDictionary(struct); function referenced in the "Structs" section<br>
for deserialization you must manually convert the dictionary keys and their values to structure fields using code(of course you can make a function to do that for you)

Also, if you put a structure in JSONSerialize(type); without converting it to a dictionary, you're getting JSON of a list of struct field names, the name of the variable or parameter that holds the structure's instance(so if you put a struct in a function the parameter is the pointer, it would only be a parameter's name if the struct was assigned inside a function to a parameter), and the name of the structure(referred to as typename, since a structure is like a custom type), so your pretty much getting every field/property of the struct class I wrote in C# 
-->