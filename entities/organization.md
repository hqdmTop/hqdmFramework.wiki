# Organization

> A [`state_of_organization`][1], that is also a [`party`][2], and a [`socially_constructed_object`][3] that is an organized body of people.

## Attributes

- `member_of`: A `member_of` relationship type where an `organization` may be a `member_of` one or more [`class_of_organization`][4].
- `member_of_kind`: A `member_of_kind` relationship type where an `organization` may be a `member_of` one or more [`kind_of_organization`][5].

## Subtypes

- [`language_community`][6]

## EXPRESS Specification

![Diagram 31](diagrams/diagram_31.png)

### Schema

```
ENTITY organization
  SUBTYPE OF(state_of_organization, party, socially_constructed_object);
    SELF\state_of_organization.member_of : OPTIONAL SET [1:?] OF class_of_organization;
    SELF\party.member_of_kind            : OPTIONAL SET [1:?] OF kind_of_organization;
END_ENTITY;
```

[1]: state_of_organization
[2]: party
[3]: socially_constructed_object
[4]: class_of_organization
[5]: kind_of_organization
[6]: language_community
