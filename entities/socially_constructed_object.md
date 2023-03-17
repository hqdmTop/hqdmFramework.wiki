# Socially Constructed Object

> An [`intentionally_constructed_object`][1] that is necessarily constructed by agreement or at least acquiescence of many people.

## Attributes

- `member_of`: A `member_of` relationship type where a `socially_constructed_object` may be a member_of one or more [`class_of_socially_constructed_object`][2].
- `member_of_kind`: A `member_of_kind` where a `socially_constructed_object` may be a `member_of` one or more [`kind_of_socially_constructed_object`][3].

## Subtypes

- [`amount_of_money`][4]
- [`organization`][5]
- [`organization_component`][6]
- [`sign`][7]
- [`socially_constructed_activity`][8]

## EXPRESS Specification

![Diagram 29](diagrams/diagram_29.png)

### Schema

```
ENTITY socially_constructed_object
  SUBTYPE OF(intentionally_constructed_object, state_of_socially_constructed_object);
    SELF\intentionally_constructed_object.member_of      : OPTIONAL SET [1:?] OF class_of_socially_constructed_object;
    SELF\intentionally_constructed_object.member_of_kind : OPTIONAL SET [1:?] OF kind_of_socially_constructed_object;
END_ENTITY;
```

[1]: intentionally_constructed_object
[2]: class_of_socially_constructed_object
[3]: kind_of_socially_constructed_object
[4]: amount_of_money
[5]: organization
[6]: organization_component
[7]: sign
[8]: socially_constructed_activity
