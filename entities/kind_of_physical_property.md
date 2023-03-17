# Kind of Physical Property

> A [`class_of_physical_property`][1] where each `member_of` a [`kind_of_physical_property`][2] is of the same kind.

Example: Color, with members including red, green, and blue.

## Subtypes

- [`kind_of_physical_quantity`][3]

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY kind_of_physical_property
  SUBTYPE OF(class_of_physical_property);
END_ENTITY;
```

[1]: class_of_physical_property
[2]: kind_of_physical_property
[3]: kind_of_physical_quantity
