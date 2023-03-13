# State of Socially Constructed Object

> A [`state_of_intentionally_constructed_object`][1] that is a [`socially_constructed_object`][2] or a `temporal_part_of` a [`socially_constructed_object`][2].

## Attributes

- `member_of`: A `member_of` relationship type where a `state_of_socially_constructed_object` may be a `member_of` one or more [`class_of_state_of_socially_constructed_object`][3].
- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_socially_constructed_object` may be a `temporal_part_of` one or more [`socially_constructed_object`][2].

## EXPRESS Specification

![Diagram 29](../diagrams/diagram_29.png)

### Schema

```
ENTITY state_of_socially_constructed_object
  SUBTYPE OF(state_of_intentionally_constructed_object);
    SELF\state_of_intentionally_constructed_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_socially_constructed_object;
    SELF\state_of_intentionally_constructed_object.temporal_part_of : OPTIONAL SET [1:?] OF socially_constructed_object;
END_ENTITY;
```

[1]: state_of_intentionally_constructed_object.md
[2]: socially_constructed_object.md
[3]: class_of_state_of_socially_constructed_object.md
