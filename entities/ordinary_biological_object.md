# Ordinary Biological Object

> A [`state_of_ordinary_biological_object`][1], a [`biological_object`][2], and an [`ordinary_physical_object`][3] that is a [`biological_object`][2] that does not survive the replacement of all of its parts.

## Attributes

- `member_of` : A `member_of` relationship type where an `ordinary_biological_object` may be a `member_of` one or more [`class_of_ordinary_biological_object`][4].
- `member_of_kind` : A `member_of` relationship type where an `ordinary_biological_object` may be a `member_of` one or more [`kind_of_ordinary_biological_object`][5].

## Subtypes

- [`biological_system`][6]

## EXPRESS Specification

![Diagram 21](diagrams/diagram_21.png)

### Schema

```
ENTITY ordinary_biological_object
  SUBTYPE OF(state_of_ordinary_biological_object, biological_object, ordinary_physical_object);
    SELF\state_of_ordinary_biological_object.member_of : OPTIONAL SET [1:?] OF class_of_ordinary_biological_object;
    SELF\biological_object.member_of_kind              : OPTIONAL SET [1:?] OF kind_of_ordinary_biological_object;
END_ENTITY;
```

[1]: state_of_ordinary_biological_object
[2]: biological_object
[3]: ordinary_physical_object
[4]: class_of_ordinary_biological_object
[5]: kind_of_ordinary_biological_object
[6]: biological_system
