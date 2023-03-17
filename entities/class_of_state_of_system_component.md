# Class of State of System Component

> A [`class_of_state_of_physical_object`][1] that is [`state_of_system_component`][2] or any of its subsets.

## Subtypes

- [`class_of_installed_object`][3]
- [`class_of_state_of_biological_system_component`][4]
- [`class_of_state_of_functional_system_component`][5]
- [`class_of_state_of_organization_component`][6]
- [`class_of_system_component`][7]

## EXPRESS Specification

![Diagram 18](diagrams/diagram_18.png)

### Schema

```
ENTITY class_of_state_of_system_component
  SUBTYPE OF(class_of_state_of_physical_object);
END_ENTITY;
```

[1]: class_of_state_of_physical_object
[2]: state_of_system_component
[3]: class_of_installed_object
[4]: class_of_state_of_biological_system_component
[5]: class_of_state_of_functional_system_component
[6]: class_of_state_of_organization_component
[7]: class_of_system_component
