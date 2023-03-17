# Class of Organization Component

> A [`class_of_state_of_organization_component`][1], that is also a [`class_of_system_component`][2], and a [`class_of_socially_constructed_object`][3] that is [`organization_component`][4] or any of its subsets.

## Subtypes

- [`class_of_position`][5]
- [`kind_of_organization_component`][6]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY class_of_organization_component
  SUBTYPE OF(class_of_state_of_organization_component, class_of_system_component, class_of_socially_constructed_object);
END_ENTITY;
```

[1]: class_of_state_of_organization_component
[2]: class_of_system_component
[3]: class_of_socially_constructed_object
[4]: organization_component
[5]: class_of_position
[6]: kind_of_organization_component
