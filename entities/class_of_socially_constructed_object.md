# Class of Socially Constructed Object

> A [`class_of_intentionally_constructed_object`][1] that is [`socially_constructed_object`][2] or any of its subsets.

## Subtypes

- [`class_of_amount_of_money`][3]
- [`class_of_organization`][4]
- [`class_of_organization_component`][5]
- [`class_of_sign`][6]
- [`class_of_socially_constructed_activity`][7]
- [`king_of_socially_constructed_object`][8]

## EXPRESS Specification

![Diagram 29](diagrams/diagram_29.png)

### Schema

```
ENTITY class_of_socially_constructed_object
  SUBTYPE OF(class_of_intentionally_constructed_object, class_of_state_of_socially_constructed_object);
END_ENTITY;
```

[1]: class_of_intentionally_constructed_object
[2]: socially_constructed_object
[3]: class_of_amount_of_money
[4]: class_of_organization
[5]: class_of_organization_component
[6]: class_of_sign
[7]: class_of_socially_constructed_activity
[8]: kind_of_socially_constructed_object
