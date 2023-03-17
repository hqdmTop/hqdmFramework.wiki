# Class of State of Position

> A [`class_of_state_of_organization_component`][1] that is [`state_of_position`][2] and any of its subsets.

## Subtypes

- [`class_of_person_in_position`][3]
- [`class_of_position`][4]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY class_of_state_of_position
  SUBTYPE OF(class_of_state_of_organization_component);
END_ENTITY;
```

[1]: class_of_state_of_organization_component
[2]: state_of_position
[3]: class_of_person_in_position
[4]: class_of_position
