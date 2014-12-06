
# The rules

## property name matching

## inner object matching

## list/array

## Tuples

## index discovery

# Injection 
The property mapping will look for a injection vector in the following order

1. Constructor Injection
2. Setter Injection
3. Field Injection

final field semantic is respected.

# Property Finder

The property matching is done by the PropertyFinder. 
```java

ClassMeta<MyObject> classMeta = new ReflectionService().getClassMeta(MyObject.class);
PropertyFinder<MyObject> propertyFinder = classMeta.newPropertyFinder();

PropertyMeta<MyObject, ?> prop = propertyFinder.findProperty("my_property");

```
