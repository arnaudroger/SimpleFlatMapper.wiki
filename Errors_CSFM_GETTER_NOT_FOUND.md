# Why ?

When mapping from a source - ie. ResultSet - to an object sfm could not find a getter that would return the type of the property.

# Then what?

You will need to provide a custom getter to the framework that will build the specific type from the source object. you can also provide a getter factory that will build a getter based on the field key.

# example

[Source](https://github.com/arnaudroger/SimpleFlatMapper/blob/master/sfm/src/test/java/org/sfm/samples/CsfmGetterNotFound.java)