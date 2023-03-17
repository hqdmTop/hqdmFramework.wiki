# Class of Biological System Component

> A [`class_of_biological_object`][1], [`class_of_state_of_biological_system_component`][2], and [`class_of_system_component`][3] that is [`biological_system_component`][4] or any of its subsets.

## Subtypes

- [`kind_of_biological_system_component`][5]

## EXPRESS Specification

![Diagram 24](diagrams/diagram_24.png)

### Schema

```
ENTITY class_of_biological_system_component
  SUBTYPE OF(class_of_biological_object, class_of_state_of_biological_system_component, class_of_system_component);
END_ENTITY;
```

[1]: class_of_biological_object
[2]: class_of_state_of_biological_system_component
[3]: class_of_system_component
[4]: biological_system_component
[5]: kind_of_biological_system_component
