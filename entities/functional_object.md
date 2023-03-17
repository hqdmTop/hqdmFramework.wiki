# Functional Object

> An [`intentionally_constructed_object`][1] that is also a [`physical_object`][2] that has an `intended_role`.

## Attributes

- `member_of`: A `member_of` relationship type where a `functional_object` may be a `member_of` one or more [`class_of_functional_object`][3].
- `intended_role`: A relationship type where a `functional_object` has one or more intended role(s).
- `member_of_kind`: A `member_of_kind` relationship type where a `functional_object` may be a `member_of` one or more [`kind_of_functional_object`][4].

## Subtypes

- [`functional_system_component`][5]
- [`ordinary_functional_object`][6]

## EXPRESS Specification

![Diagram 26](diagrams/diagram_26.png)

### Schema

```
ENTITY functional_object
  SUBTYPE OF(intentionally_constructed_object, state_of_functional_object, physical_object);
    SELF\intentionally_constructed_object.member_of      : OPTIONAL SET [1:?] OF class_of_functional_object;
    intended_role                                        : SET [1:?] OF role;
    SELF\intentionally_constructed_object.member_of_kind : OPTIONAL SET [1:?] OF kind_of_functional_object;
END_ENTITY;
```

[1]: intentionally_constructed_object
[2]: physical_object
[3]: class_of_functional_object
[4]: kind_of_functional_object
[5]: functional_system_component
[6]: ordinary_functional_object
