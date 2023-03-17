# Class of State of Functional System

> A [`class_of_state_of_ordinary_functional_object`][1] that is also a [`class_of_state_of_system`][2] that is [`state_of_functional_system`][3] or any of its subsets.

## Subtypes

- [`class_of_functional_system_component`][4]
- [`class_of_installed_functional_system_component`][5]

## EXPRESS Specification

![Diagram 28](diagrams/diagram_28.png)

### Schema

```
ENTITY class_of_state_of_functional_system
  SUBTYPE OF(class_of_state_of_ordinary_functional_object, class_of_state_of_system);
END_ENTITY;
```

[1]: class_of_state_of_ordinary_functional_object
[2]: class_of_state_of_system
[3]: state_of_functional_system
[4]: class_of_functional_system_component
[5]: class_of_installed_functional_system_component
