# Class of Physical Quantity

> A [`class_of_physical_property`][1] that is [`physical_quantity`][2] or any of its subsets.

## Subtypes

- [`kind_of_physical_quantity`][3]

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY class_of_physical_quantity
  SUBTYPE OF(class_of_physical_property);
END_ENTITY;
```

[1]: class_of_physical_property
[2]: physical_quantity
[3]: kind_of_physical_quantity
