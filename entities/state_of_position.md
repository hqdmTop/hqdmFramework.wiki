# State of Position

> A [`state_of_organization_component`][1] that is a [`position`][2] or a `temporal_part_of` a [`position`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_position` may be a `temporal_part_of` one or more [`position`][2].
- `member_of`: A `member_of` relationship type where a `state_of_position` may be a `member_of` one or more [`class_of_state_of_position`][3].

## Subtypes

- [`person_in_position`][4]
- [`position`][2]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY state_of_position
  SUBTYPE OF(state_of_organization_component);
    SELF\state_of_organization_component.temporal_part_of : OPTIONAL SET [1:?] OF position;
    SELF\state_of_organization_component.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_position;
END_ENTITY;
```

[1]: state_of_organization_component
[2]: position
[3]: class_of_state_of_position
[4]: person_in_position
