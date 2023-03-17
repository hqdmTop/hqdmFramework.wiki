# Class of State of Biological System Component

> A [`class_of_state_of_biological_object`][1] and [`class_of_state_of_system_component`][2] that is [`state_of_biological_system_component`][3] or any of its subsets.

## Subtypes

- [`class_of_biological_system`][4]
- [`class_of_state_of_person`][5]

## EXPRESS Specification

![Diagram 24](diagrams/diagram_24.png)

### Schema

```
ENTITY class_of_state_of_biological_system_component
  SUBTYPE OF(class_of_state_of_biological_object, class_of_state_of_system_component);
END_ENTITY;
```

[1]: class_of_state_of_biological_object
[2]: class_of_state_of_system_component
[3]: state_of_biological_system_component
[4]: class_of_biological_system
[5]: class_of_state_of_person
