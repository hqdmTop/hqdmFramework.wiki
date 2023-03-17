# Class of System Component

> A [`class_of_state_of_system_component`][1] that is also a [`class_of_physical_object`][2] that is [`system_component`][3] or any of its subsets.

## Subtypes

- [`class_of_biological_system_component`][4]
- [`class_of_functional_system_component`][5]
- [`class_of_organization_component`][6]
- [`kind_of_system_component`][7]

## EXPRESS Specification

![Diagram 18](diagrams/diagram_18.png)

### Schema

```
ENTITY class_of_system_component
  SUBTYPE OF(class_of_state_of_system_component, class_of_physical_object);
END_ENTITY;
```

[1]: class_of_state_of_system_component
[2]: class_of_physical_object
[3]: system_component
[4]: class_of_biological_system_component
[5]: class_of_functional_system_component
[6]: class_of_organization_component
[7]: kind_of_system_component
