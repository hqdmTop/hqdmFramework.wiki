# Kind of Physical Object

> A [`class_of_physical_object`][1] that is also a [`kind_of_individual`][2] where each [`physical_object`][3] has members that are of the same kind.

## Subtypes

- [`kind_of_biological_object`][4]
- [`kind_of_functional_object`][5]
- [`kind_of_ordinary_physical_object`][6]
- [`kind_of_system_component`][7]

## EXPRESS Specification

![Diagram 9](diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_physical_object
  SUBTYPE OF(class_of_physical_object, kind_of_individual);
END_ENTITY;
```

[1]: class_of_physical_object
[2]: kind_of_individual
[3]: physical_object
[4]: kind_of_biological_object
[5]: kind_of_functional_object
[6]: kind_of_ordinary_physical_object
[7]: kind_of_system_component
