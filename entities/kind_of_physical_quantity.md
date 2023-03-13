# Kind of Physical Quantity

> A [`class_of_physical_quantity`][1] that is also a [`kind_of_physical_property`][2] such that each `member_of` the same `kind_of_physical_quantity` is comparable to the others.

Example: Temperature and pressure are members of `kind_of_physical_quantity`.

## EXPRESS Specification

![Diagram 12](../diagrams/diagram_12.png)

### Schema

```
ENTITY kind_of_physical_quantity
  SUBTYPE OF(class_of_physical_quantity, kind_of_physical_property);
END_ENTITY;
```

[1]: class_of_physical_quantity.md
[2]: kind_of_physical_property.md
