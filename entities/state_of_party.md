# State of Party

> A [`state_of_system`][1] that is a party or a `temporal_part_of` a [`party`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_party` may be a `temporal_part_of` one or more [`party`][2].
- `member_of`: A `member_of` relationship type where a `state_of_party` may be a `member_of` one or more [`class_of_state_of_party`][3].

## EXPRESS Specification

![Diagram 30](../diagrams/diagram_30.png)

### Schema

```
ENTITY state_of_party
  ABSTRACT
  SUBTYPE OF(state_of_system);
    SELF\state_of_system.temporal_part_of : OPTIONAL SET [1:?] OF party;
    SELF\state_of_system.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_party;
END_ENTITY;
```

[1]: state_of_system.md
[2]: party.md
[3]: class_of_state_of_party.md
