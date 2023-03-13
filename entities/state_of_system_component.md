# State of System Component

> A [`state_of_physical_object`][1] that is a [`system_component`][2] or a `temporal_part_of` a [`system_component`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_system_component` may be a `temporal_part_of` one or more [`system_component`][2].
- `member_of`: A `member_of` relationship type where a `state_of_system_component` may be a `member_of` one or more [`class_of_state_of_system_component`][3].

## EXPRESS Specification

![Diagram 18](../diagrams/diagram_18.png)

### Schema

```
ENTITY state_of_system_component
  SUBTYPE OF(state_of_physical_object);
    SELF\state_of_physical_object.temporal_part_of : OPTIONAL SET [1:?] OF system_component;
    SELF\state_of_physical_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_system_component;
END_ENTITY;
```

[1]: state_of_physical_object.md
[2]: system_component.md
[3]: class_of_state_of_system_component.md
