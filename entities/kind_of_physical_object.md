# Kind of Physical Object

> A [`class_of_physical_object`][1] that is also a [`kind_of_individual`][2] where each [`physical_object`][3] has members that are of the same kind.

## EXPRESS Specification

![Diagram 9](../diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_physical_object
  SUBTYPE OF(class_of_physical_object, kind_of_individual);
END_ENTITY;
```

[1]: class_of_physical_object.md
[2]: kind_of_individual.md
[3]: physical_object.md
