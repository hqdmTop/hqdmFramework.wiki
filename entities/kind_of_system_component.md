# Kind of System Component

> A [`class_of_system_component`][1] that is also a [`kind_of_physical_object`][2] where all the members are of the same kind.

## EXPRESS Specification

![Diagram 10](../diagrams/diagram_10.png)

### Schema

```
ENTITY kind_of_system_component
  SUBTYPE OF(class_of_system_component, kind_of_physical_object);
END_ENTITY;
```

[1]: class_of_system_component.md
[2]: kind_of_physical_object.md
