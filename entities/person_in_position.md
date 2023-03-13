# Person in Position

> A [`state_of_position`][1], that is also a [`state_of_person`][2], and an [`installed_object`][3] that is a [`person`][4] while they are in a [`position`][5] and also the [`position`][5] while it is filled by the [`person`][4].

## Attributes

- `member_of` : A `member_of` relationship type where a `person_in_position` may be a `member_of` one or more [`class_of_person_in_position`][6].

## EXPRESS Specification

![Diagram 33](../diagrams/diagram_33.png)

### Schema

```
ENTITY person_in_position
  SUBTYPE OF(state_of_position, state_of_person, installed_object);
    SELF\state_of_position.member_of : OPTIONAL SET [1:?] OF class_of_person_in_position;
END_ENTITY;
```

[1]: state_of_position.md
[2]: state_of_person.md
[3]: installed_object.md
[4]: person.md
[5]: position.md
[6]: class_of_person_in_position.md
