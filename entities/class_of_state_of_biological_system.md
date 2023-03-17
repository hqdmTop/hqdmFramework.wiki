# Class of State of Biological System

> A [`class_of_state_of_ordinary_biological_object`][1] and [`class_of_state_of_system`][2] that is [`state_of_biological_system`][3] or any of its subsets.

## Subtypes

- [`class_of_biological_system_component`][4]
- [`class_of_in_place_biological_component`][5]

## EXPRESS Specification

![Diagram 22](diagrams/diagram_22.png)

### Schema

```
ENTITY class_of_state_of_biological_system
  SUBTYPE OF(class_of_state_of_ordinary_biological_object, class_of_state_of_system);
END_ENTITY;
```

[1]: class_of_state_of_ordinary_biological_object
[2]: class_of_state_of_system
[3]: state_of_biological_system
[4]: class_of_biological_system_component
[5]: class_of_in_place_biological_component
