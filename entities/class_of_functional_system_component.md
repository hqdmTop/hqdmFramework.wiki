# Class of Functional System Component

> A [`class_of_state_of_functional_system_component`][1], and [`class_of_system_component`][2] that is [`functional_system_component`][3] and any of its subsets.

## Subtypes

- [`kind_of_functional_system_component`][4]

## EXPRESS Specification

![Diagram 28](diagrams/diagram_28.png)

### Schema

```
ENTITY class_of_functional_system_component
  SUBTYPE OF(class_of_state_of_functional_system_component, class_of_system_component);
END_ENTITY;
```

[1]: class_of_state_of_functional_system_component
[2]: class_of_system_component
[3]: functional_system_component
[4]: kind_of_functional_system_component
