# Class of Party

> A [`class_of_system`][1] that is [`party`][2] or any of its subtypes.

## Subtypes

- [`class_of_organization`][3]
- [`class_of_person`][4]
- [`kind_of_party`][5]

## EXPRESS Specification

![Diagram 30](diagrams/diagram_30.png)

### Schema

```
ENTITY class_of_party
  SUBTYPE OF(class_of_system, class_of_state_of_party);
END_ENTITY;
```

[1]: class_of_system
[2]: party
[3]: class_of_organization
[4]: class_of_person
[5]: kind_of_party
