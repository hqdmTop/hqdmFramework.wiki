# State of Organization Component

> A [`state_of_system_component`][1] that is also a [`state_of_socially_constructed_object`][2] that is a `temporal_part_of` an [`organization_component`][3].

## Attributes

- `temporal_part_of` : A `temporal_part_of` relationship type where a `state_of_organization_component` may be a `temporal_part_of` one or more [`organization_component`][3].
- `member_of` : A `member_of` relationship type where a `state_of_organization_component` may be a `member_of` one or more [`class_of_state_of_organization_component`][4].

## Subtypes

- [`organization_component`][3]
- [`state_of_position`][5]

## EXPRESS Specification

![Diagram 33](diagrams/diagram_33.png)

### Schema

```
ENTITY state_of_organization_component
  SUBTYPE OF(state_of_system_component, state_of_socially_constructed_object);
    SELF\state_of_system_component.temporal_part_of : OPTIONAL SET [1:?] OF organization_component;
    SELF\state_of_system_component.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_organization_component;
END_ENTITY;
```

[1]: state_of_system_component
[2]: state_of_socially_constructed_object
[3]: organization_component
[4]: class_of_state_of_organization_component
[5]: state_of_position
