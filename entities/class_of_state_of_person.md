# Class of State of Person

> A [`class_of_state_of_biological_system`][1] and [`class_of_state_of_party`][2] that is [`state_of_person`][3] or any of its subsets.

## Subtypes

- [`class_of_person`][4]

## EXPRESS Specification

![Diagram 23](diagrams/diagram_23.png)

### Schema

```
ENTITY class_of_state_of_person
  SUBTYPE OF(class_of_state_of_biological_system, class_of_state_of_party);
END_ENTITY;
```

[1]: class_of_state_of_biological_system
[2]: class_of_state_of_party
[3]: state_of_person
[4]: class_of_person
