# Kind of Ordinary Physical Object

> A [`class_of_ordinary_physical_object`][1] that is also a [`kind_of_physical_object`][2] where each [`ordinary_physical_object`][3] has members that are of the same kind.

## EXPRESS Specification

![Diagram 9](../diagrams/diagram_09.png)

### Schema

```
ENTITY kind_of_ordinary_physical_object
  SUBTYPE OF(class_of_ordinary_physical_object, kind_of_physical_object);
END_ENTITY;
```

[1]: class_of_ordinary_physical_object.md
[2]: kind_of_physical_object.md
[3]: ordinary_physical_object.md
