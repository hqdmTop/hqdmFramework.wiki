# Class of System Component

> A [`class_of_state_of_system_component`][1] that is also a [`class_of_physical_object`][2] that is [`system_component`][3] or any of its subsets.

## EXPRESS Specification

![Diagram 18](../diagrams/diagram_18.png)

### Schema

```
ENTITY class_of_system_component
  SUBTYPE OF(class_of_state_of_system_component, class_of_physical_object);
END_ENTITY;
```

[1]: class_of_state_of_system_component.md
[2]: class_of_physical_object.md
[3]: system_component.md
