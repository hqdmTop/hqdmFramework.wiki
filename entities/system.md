# System

> An [`ordinary_physical_object`][1] that is an organized or connected group of [`physical_object`][2].

## Attributes

- `member_of`: A `member_of` relationship type where a [`system`][3] may be a `member_of` one or more [`class_of_system`][4].
- `member_of_kind`: A `member_of_kind` relationship type where a system may be a `member_of` one or more [`kind_of_system`][5].

## Subtypes

- [`biological_system`][6]
- [`functional_system`][7]
- [`party`][8]

## EXPRESS Specification

![Diagram 17](diagrams/diagram_17.png)

### Schema

```
ENTITY system
  SUBTYPE OF(state_of_system, ordinary_physical_object);
    SELF\state_of_system.member_of               : OPTIONAL SET [1:?] OF class_of_system;
    SELF\ordinary_physical_object.member_of_kind : OPTIONAL SET [1:?] OF kind_of_system;
END_ENTITY;
```

[1]: ordinary_physical_object
[2]: physical_object
[3]: system
[4]: class_of_system
[5]: kind_of_system
[6]: biological_system
[7]: functional_system
[8]: party
