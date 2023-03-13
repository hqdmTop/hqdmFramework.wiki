# Functional System

> Any [`state_of_functional_system`][1] that is also an [`ordinary_functional_object`][2] and a [`system`][3].

## Attributes

- `member_of`: A `member_of` relationship type where a `functional_system` may be a `member_of` one or more [`class_of_functional_system`][4].
- `member_of_kind`: A `member_of_kind` relationship type where a `functional_system` may be a `member_of` one or more [`kind_of_functional_system`][5].

## EXPRESS Specification

![Diagram 28](../diagrams/diagram_28.png)

### Schema

```
ENTITY functional_system
  SUBTYPE OF(system, state_of_functional_system, ordinary_functional_object);
    SELF\system.member_of      : OPTIONAL SET [1:?] OF class_of_functional_system;
    SELF\system.member_of_kind : OPTIONAL SET [1:?] OF kind_of_functional_system;
END_ENTITY;
```

[1]: state_of_functional_system.md
[2]: ordinary_functional_object.md
[3]: system.md
[4]: class_of_functional_system.md
[5]: kind_of_functional_system.md
