# Physical Object

> An [`individual`][1] that consists of a distribution of matter and/or energy.

## Attributes

- `member_of`: A `member_of` relationship type where a `physical_object` may be a `member_of` one or more [`class_of_physical_object`][2].
- `member_of_kind`: A `member_of` relationship type where a `physical_object` may be a `member_of` one or more [`kind_of_physical_object`][3].

## Subtypes

- [`amount_of_money`][4]
- [`biological_object`][5]
- [`functional_object`][6]
- [`ordinary_physical_object`][7]
- [`system_component`][8]

## EXPRESS Specification

![Diagram 7](diagrams/diagram_07.png)

### Schema

```
ENTITY physical_object
  SUBTYPE OF(individual, state_of_physical_object);
    SELF\individual.member_of      : OPTIONAL SET [1:?] OF class_of_physical_object;
    SELF\individual.member_of_kind : OPTIONAL SET [1:?] OF kind_of_physical_object;
END_ENTITY;
```

[1]: individual
[2]: class_of_physical_object
[3]: kind_of_physical_object
[4]: amount_of_money
[5]: biological_object
[6]: functional_object
[7]: ordinary_physical_object
[8]: system_component
