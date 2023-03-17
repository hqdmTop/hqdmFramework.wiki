# Class of Amount of Money

> A [`class_of_state_of_amount_of_money`][1], that is also a [`class_of_socially_constructed_object`][2], and a [`class_of_physical_object`][3] that is [`amount_of_money`][4] or any of its subsets.

## Subtypes

- [`currency`][5]
- [`price`][6]

## EXPRESS Specification

![Diagram 34](diagrams/diagram_34.png)

### Schema

```
ENTITY class_of_amount_of_money
  SUBTYPE OF(class_of_state_of_amount_of_money, class_of_socially_constructed_object, class_of_physical_object);
END_ENTITY;
```

[1]: class_of_state_of_amount_of_money
[2]: class_of_socially_constructed_object
[3]: class_of_physical_object
[4]: amount_of_money
[5]: currency
[6]: price
