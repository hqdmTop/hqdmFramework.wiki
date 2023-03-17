# State of Organization

> A [`state_of_party`][1] that is also a [`state_of_socially_constructed_object`][2] that is an [`organization`][3] or a `temporal_part_of` an [`organization`][3].

## Attributes

- `temporal_part_of` : A `temporal_part_of` relationship type where a `state_of_organization` may be a `temporal_part_of` one or more [`organization`][3].
- `member_of` : A `member_of` relationship type where a `state_of_organization` may be a `member_of` one or more [`class_of_state_of_organization`][4].

## Subtypes

- [`organization`][3]
- [`state_of_language_community`][5]

## EXPRESS Specification

![Diagram 31](diagrams/diagram_31.png)

### Schema

```
ENTITY state_of_organization
  SUBTYPE OF(state_of_party, state_of_socially_constructed_object);
    SELF\state_of_party.temporal_part_of : OPTIONAL SET [1:?] OF organization;
    SELF\state_of_party.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_organization;
END_ENTITY;
```

[1]: state_of_party
[2]: state_of_socially_constructed_object
[3]: organization
[4]: class_of_state_of_organization
[5]: state_of_language_community
