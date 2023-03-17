# Kind of Organization Component

> A [`class_of_organization_component`][1] that is also a [`kind_of_system_component`][2] whose members are all of the same kind.

## Subtypes

- [`kind_of_position`][3]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY kind_of_organization_component
  SUBTYPE OF(class_of_organization_component, kind_of_system_component, kind_of_socially_constructed_object);
END_ENTITY;
```

[1]: class_of_organization_component
[2]: kind_of_system_component
[3]: kind_of_position
