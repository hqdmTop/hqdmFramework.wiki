# Kind of Socially Constructed Object

> A [`class_of_socially_constructed_object`][1] that is also a [`kind_of_intentionally_constructed_object`][2] where each `kind_of_socially_constructed_object` has members that are of the same kind.

## Subtypes

- [`kind_of_organization`][3]
- [`kind_of_organization_component`][4]

## EXPRESS Specification

![Diagram 9](diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_socially_constructed_object
  SUBTYPE OF(class_of_socially_constructed_object, kind_of_intentionally_constructed_object);
END_ENTITY;
```

[1]: class_of_socially_constructed_object
[2]: kind_of_intentionally_constructed_object
[3]: kind_of_organization
[4]: kind_of_organization_component
