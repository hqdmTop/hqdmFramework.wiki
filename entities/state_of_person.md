# State of Person

> A [`state_of_biological_system`][1] and [`state_of_party`][2] that is a [`person`][3] or a `temporal_part_of` a [`person`][3].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_person` may be a `temporal_part_of` one or more [`person`][3].
- `member_of`: A `member_of` relationship type where a `state_of_person` may be a `member_of` one or more [`class_of_state_of_person`][4].

## Subtypes

- [`employee`][5]
- [`person`][3]
- [`person_in_position`][6]

## EXPRESS Specification

![Diagram 23](diagrams/diagram_23.png)

### Schema

```
ENTITY state_of_person
  SUBTYPE OF(state_of_biological_system, state_of_party);
    SELF\state_of_biological_system.temporal_part_of : OPTIONAL SET [1:?] OF person;
    SELF\state_of_biological_system.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_person;
END_ENTITY;
```

[1]: state_of_biological_system
[2]: state_of_party
[3]: person
[4]: class_of_state_of_person
[5]: employee
[6]: person_in_position
