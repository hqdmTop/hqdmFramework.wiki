# Kind of Party

> A [`class_of_party`][1] that is also a [`kind_of_system`][2] where all the members are of the same kind.

## Subtypes

- [`kind_of_organization`][3]
- [`kind_of_person`][4]

## EXPRESS Specification

![Diagram 30](diagrams/diagram_30.png)

### Schema

```
ENTITY kind_of_party
  SUBTYPE OF(class_of_party, kind_of_system);
END_ENTITY;
```

[1]: class_of_party
[2]: kind_of_system
[3]: kind_of_organization
[4]: kind_of_person
