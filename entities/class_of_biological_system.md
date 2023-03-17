# Class of Biological System

> A [`class_of_state_of_biological_system`][1], [`class_of_ordinary_biological_object`][2], and [`class_of_system`][3] that is [`biological_system`][4] or any of its subsets.

## Subtypes

- [`class_of_person`][5]

## EXPRESS Specification

![Diagram 22](diagrams/diagram_22.png)

### Schema

```
ENTITY class_of_biological_system
  SUBTYPE OF(class_of_state_of_biological_system, class_of_ordinary_biological_object, class_of_system);
END_ENTITY;
```

[1]: class_of_state_of_biological_system
[2]: class_of_ordinary_biological_object
[3]: class_of_system
[4]: biological_system
[5]: class_of_person
