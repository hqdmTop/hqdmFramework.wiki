# Party

> A [`state_of_party`][1] that is also a [`system`][2] that is a [`person`][3] or an [`organization`][4].

## Attributes

- `member_of`: A `member_of` relationship type where a `party` may be a `member_of` one or more [`class_of_party`][5].
- `member_of_kind`: A `member_of_kind` relationship type where each `party` may be a `member_of` one or more [`kind_of_party`][6].

## Subtypes

- [`organization`][7]
- [`person`][8]

## EXPRESS Specification

![Diagram 30](diagrams/diagram_30.png)

### Schema

```
ENTITY party
  ABSTRACT
  SUBTYPE OF(state_of_party, system);
    SELF\state_of_party.member_of : OPTIONAL SET [1:?] OF class_of_party;
    SELF\system.member_of_kind    : OPTIONAL SET [1:?] OF kind_of_party;
END_ENTITY;
```

[1]: state_of_party
[2]: system
[3]: person
[4]: organization
[5]: class_of_party
[6]: kind_of_party
[7]: organization
[8]: person
