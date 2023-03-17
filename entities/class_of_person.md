# Class of Person

> A [`class_of_biological_system`][1], [`class_of_state_of_person`][2] and [`class_of_party`][3] that is [`person`][4] or any of its subsets.

## Subtypes

- [`kind_of_person`][5]

## EXPRESS Specification

![Diagram 23](diagrams/diagram_23.png)

### Schema

```
ENTITY class_of_person
  SUBTYPE OF(class_of_biological_system, class_of_state_of_person, class_of_party);
END_ENTITY;
```

[1]: class_of_biological_system
[2]: class_of_state_of_person
[3]: class_of_party
[4]: party
[5]: kind_of_person
