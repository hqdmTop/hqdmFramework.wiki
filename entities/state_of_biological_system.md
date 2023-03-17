# State of Biological System

> A `state_of_ordinary_biological_object` and [`state_of_system`][1] that is [`biological_system`][2] or a `temporal_part_of` a [`biological_system`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_biological_system` may be a `temporal_part_of` one or more [`biological_system`][2].
- `member_of`: A `member_of_relationship` type where a `state_of_biological_system` may be a `member_of` one or more [`class_of_state_of_biological_system`][3].

## Subtypes

- [`biological_system`][2]
- [`state_of_person`][4]

## EXPRESS Specification

![Diagram 22](diagrams/diagram_22.png)

### Schema

```
ENTITY state_of_biological_system
  SUBTYPE OF(state_of_ordinary_biological_object, state_of_system);
    SELF\state_of_ordinary_biological_object.temporal_part_of : OPTIONAL SET [1:?] OF biological_system;
    SELF\state_of_ordinary_biological_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_biological_system;
END_ENTITY;
```

[1]: state_of_system
[2]: biological_system
[3]: class_of_state_of_biological_system
[4]: state_of_person
