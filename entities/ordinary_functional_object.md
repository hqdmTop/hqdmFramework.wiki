# Ordinary Functional Object

> Any [`state_of_ordinary_functional_object`][1] and [`ordinary_physical_object`][2] that is a [`functional_object`][3].

## Attributes

- `member_of`: A `member_of` relationship type where an `ordinary_functional_object` may be a `member_of` one or more [`class_of_ordinary_functional_object`][4].
- `member_of_kind`: A `member_of` relationship type where an `ordinary_functional_object` may be a `member_of` one or more [`kind_of_ordinary_functional_object`][5].

## Subtypes

- [`functional_system`][6]
- [`sales_product_instance`][7]

## EXPRESS Specification

![Diagram 21](diagrams/diagram_21.png)

### Schema

```
ENTITY ordinary_functional_object
  SUBTYPE OF(functional_object, state_of_ordinary_functional_object, ordinary_physical_object);
    SELF\functional_object.member_of      : OPTIONAL SET [1:?] OF class_of_ordinary_functional_object;
    SELF\functional_object.member_of_kind : OPTIONAL SET [1:?] OF kind_of_ordinary_functional_object;
END_ENTITY;
```

[1]: state_of_ordinary_functional_object
[2]: ordinary_physical_object
[3]: functional_object
[4]: class_of_ordinary_functional_object
[5]: kind_of_ordinary_functional_object
[6]: functional_system
[7]: sales_product_instance
