# Kind of Position

> A [`class_of_position`][1] that is also a [`kind_of_organization_component`][2] where all the members are of the same kind.

## EXPRESS Specification

![Diagram 33](../diagrams/diagram_33.png)

### Schema

```
ENTITY kind_of_position
  SUBTYPE OF(class_of_position, kind_of_organization_component);
END_ENTITY;
```

[1]: class_of_position.md
[2]: kind_of_organization_component.md
