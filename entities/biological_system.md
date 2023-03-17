# Biological System

> Any system that is also an [`ordinary_biological_object`][1] and a [`state_of_biological_system`][2].

## Attributes

- `member_of` : A `member_of` relationship type where a `biological_system` may be a `member_of` one or more [`class_of_biological_system`][3].
- `natural_role` : A `member_of` relationship type where a `biological_system` has a natural [`role`][4] that it plays
  - Example: My circulatory system has the natural role of circulating blood around the body.
- `member_of_kind` : A `member_of_kind` relationship type where a `biological_system` may be a `member_of` one or more [`kind_of_biological_system`][5].

## Subtypes

- [`person`][6]

## EXPRESS Specification

![Diagram 22](diagrams/diagram_22.png)

### Schema

```
ENTITY biological_system
  SUBTYPE OF(ordinary_biological_object, state_of_biological_system, system);
    SELF\ordinary_biological_object.member_of      : OPTIONAL SET [1:?] OF class_of_biological_system;
    natural_role                                   : role;
    SELF\ordinary_biological_object.member_of_kind : OPTIONAL SET [1:?] OF kind_of_biological_system;
END_ENTITY;
```

[1]: ordinary_biological_object
[2]: state_of_biological_system
[3]: class_of_biological_system
[4]: role
[5]: kind_of_biological_system
[6]: person
