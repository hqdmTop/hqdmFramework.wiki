# State of Physical Object

> A [`state`][1] that is a [`physical_object`][2] or a `temporal_part_of` a [`physical_object`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_physical_object` may be a `temporal_part_of` one or more [`physical_object`][2].
- `member_of`: A `member_of` relationship type where a `state_of_physical_object` may be a `member_of` one or more [`class_of_state_of_physical_object`][3].

## EXPRESS Specification

![Diagram 7](../diagrams/diagram_07.png)

### Schema

```
ENTITY state_of_physical_object
  SUBTYPE OF(state);
    SELF\state.temporal_part_of : OPTIONAL SET [1:?] OF physical_object;
    SELF\state.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_physical_object;
END_ENTITY;
```

[1]: state.md
[2]: physical_object.md
[3]: class_of_state_of_physical_object.md
