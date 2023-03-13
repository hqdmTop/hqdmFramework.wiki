# Kind of Functional System Component

> A [`class_of_functional_system_component`][1] that is also a [`kind_of_system_component`][2] where each `member_of` a [`kind_of_functional_system_component`][3] is of the same kind.

## EXPRESS Specification

![Diagram 10](../diagrams/diagram_10.png)

### Schema

```
ENTITY kind_of_functional_system_component
  SUBTYPE OF(class_of_functional_system_component, kind_of_system_component);
END_ENTITY;
```

[1]: class_of_functional_system_component.md
[2]: kind_of_system_component.md
[3]: kind_of_functional_system_component.md
