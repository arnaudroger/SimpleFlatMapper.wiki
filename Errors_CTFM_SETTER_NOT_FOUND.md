# Why ?

When mapping from an object to a target - ie. PreparedStatement - sfm could not find a setter on the target that can take the type of the property.

# Then what?

You will need to provide a custom setter to the framework that will build the specific type from the source object. you can also provide a setter factory that will build a getter based on the field key.

# example