# Person

> A [`biological_system`][1] that is also, a [`state_of_person`][2], and a [`party`][3] that is a human being.

## Attributes

- `member_of`: A `member_of` relationship type where a `person` may be a `member_of` one or more [`class_of_person`][4].
- `member_of_kind`: A `member_of_kind` relationship type where a person may be a `member_of` one or more [`kind_of_person`][5].

## EXPRESS Specification

![Diagram 23](../diagrams/diagram_23.png)

### Schema

```
ENTITY person
  SUBTYPE OF(biological_system, state_of_person, party);
    SELF\biological_system.member_of      : OPTIONAL SET [1:?] OF class_of_person;
    SELF\biological_system.member_of_kind : OPTIONAL SET [1:?] OF kind_of_person;
END_ENTITY;
```

[1]: biological_system.md
[2]: state_of_person.md
[3]: party.md
[4]: class_of_person.md
[5]: kind_of_person.md
