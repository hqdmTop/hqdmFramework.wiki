# State of Sales Product Instance

> A [`state_of_ordinary_functional_object`][1] that is a [`sales_product_instance`][2] or a `temporal_part_of` one.

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_sales_product_instance` may be a `temporal_part_of` one or more [`sales_product_instance`][2].
- `member_of`: A `member_of` relationship type where a `state_of_sales_product_instance` may be a `member_of` one or more [`class_of_state_of_sales_product_instance`][3].

## Subtypes

- [`sales_product_instance`][2]

## EXPRESS Specification

![Diagram 43](diagrams/diagram_43.png)

### Schema

```
ENTITY state_of_sales_product_instance
  SUBTYPE OF(state_of_ordinary_functional_object);
    SELF\state_of_ordinary_functional_object.temporal_part_of : OPTIONAL SET [1:?] OF sales_product_instance;
    SELF\state_of_ordinary_functional_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_sales_product_instance;
END_ENTITY;
```

[1]: state_of_ordinary_functional_object
[2]: sales_product_instance
[3]: class_of_state_of_sales_product_instance
