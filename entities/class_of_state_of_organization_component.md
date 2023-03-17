# Class of State of Organization Component

> A [`class_of_state_of_system_component`][1] that is also a [`class_of_state_of_socially_constructed_object`][2] that is [`state_of_organization_component`][3] or any of its subsets.

## Subtypes

- [`class_of_organization_component`][4]
- [`class_of_state_of_position`][5]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY class_of_state_of_organization_component
  SUBTYPE OF(class_of_state_of_system_component, class_of_state_of_socially_constructed_object);
END_ENTITY;
```

[1]: class_of_state_of_system_component
[2]: class_of_state_of_socially_constructed_object
[3]: state_of_organization_component
[4]: class_of_organization_component
[5]: class_of_state_of_position
