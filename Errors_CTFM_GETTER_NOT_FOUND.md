# Why ?

When mapping from an object to a target - ie. PreparedStatement - sfm could not find a getter that would return the value of the property.

# Then what?

You will need to provide a custom getter to the framework that will build the specific type from the source object. you can also provide a getter factory that will build a getter based on the field key.

# example