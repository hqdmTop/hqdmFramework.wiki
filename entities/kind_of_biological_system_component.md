# Kind of Biological System Component

> A [`class_of_biological_system_component`][1] that is also a [`kind_of_system_component`][2] where all the member components play the same role in some [`biological_system`][3].

## EXPRESS Specification

![Diagram 10](../diagrams/diagram_10.png)

### Schema

```
ENTITY kind_of_biological_system_component
  SUBTYPE OF(class_of_biological_system_component, kind_of_system_component);
END_ENTITY;
```

[1]: class_of_biological_system_component.md
[2]: kind_of_system_component.md
[3]: biological_system.md
