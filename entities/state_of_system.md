# State of System

> A [`state_of_ordinary_physical_object`][1] that is a [`system`][2] or a `temporal_part_of` a [`system`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_system` may be a `temporal_part_of` one or more [`system`][2].
- `member_of`: A `member_of` relationship type where a `state_of_system` may be a `member_of` one or more [`class_of_state_of_system`][3].

## Subtypes

- [`state_of_biological_system`][4]
- [`state_of_functional_system`][5]
- [`state_of_party`][6]
- [`system`][2]

## EXPRESS Specification

![Diagram 17](diagrams/diagram_17.png)

### Schema

```
ENTITY state_of_system
  SUBTYPE OF(state_of_ordinary_physical_object);
    SELF\state_of_ordinary_physical_object.temporal_part_of : OPTIONAL SET [1:?] OF system;
    SELF\state_of_ordinary_physical_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_system;
END_ENTITY;
```

[1]: state_of_ordinary_physical_object
[2]: system
[3]: class_of_state_of_system
[4]: state_of_biological_system
[5]: state_of_functional_system
[6]: state_of_party
