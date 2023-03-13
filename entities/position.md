# Position

> An [`organization_component`][1] that is also a [`state_of_position`][2] that may be held by a person.

Note: Normally a position is held by one person at a time, but this does not have to be the case.

## Attributes

- `member_of`: A `member_of` relationship type where a `position` may be a `member_of` one or more [`class_of_position`][3].
- `member_of_kind`: A `member_of_kind` relationship type where a `position` may be a `member_of` one or more [`kind_of_position`][4].

## EXPRESS Specification

![Diagram 33](../diagrams/diagram_33.png)

### Schema

```
ENTITY position
  SUBTYPE OF(organization_component, state_of_position);
    SELF\organization_component.member_of      : OPTIONAL SET [1:?] OF class_of_position;
    SELF\organization_component.member_of_kind : OPTIONAL SET [1:?] OF kind_of_position;
END_ENTITY;
```

[1]: organization_component.md
[2]: state_of_position.md
[3]: class_of_position.md
[4]: kind_of_position.md
