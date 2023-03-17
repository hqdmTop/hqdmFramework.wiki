# Ordinary Physical Object

> A [`physical_object`][1] that does not survive changing all its parts at once.

## Attributes

- `member_of`: A `member_of` relationship type where an `ordinary_physical_object` may be a `member_of` one or more [`class_of_ordinary_physical_object`][2].
- member_of_kind: A `member_of_kind` relationship type where an `ordinary_physical_object` may be a `member_of` one or more [`kind_of_ordinary_physical_object`][3].

## Subtypes

- [`ordinary_biological_object`][4]
- [`ordinary_functional_object`][5]
- [`system`][6]

## EXPRESS Specification

![Diagram 08](diagrams/diagram_08.png)

### Schema

```
ENTITY ordinary_physical_object
  SUBTYPE OF(physical_object, state_of_ordinary_physical_object);
    SELF\physical_object.member_of      : OPTIONAL SET [1:?] OF class_of_ordinary_physical_object;
    SELF\physical_object.member_of_kind : OPTIONAL SET [1:?] OF kind_of_ordinary_physical_object;
END_ENTITY;
```

[1]: physical_object
[2]: class_of_ordinary_physical_object
[3]: kind_of_ordinary_physical_object
[4]: ordinary_biological_object
[5]: ordinary_functional_object
[6]: system
