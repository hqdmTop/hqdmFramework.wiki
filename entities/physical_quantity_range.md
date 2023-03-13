# Physical Quantity Range

> A [`physical_property_range`][1] that ranges over [`physical_quantity`][2] values.

## Attributes

- `upper_bound`: A `supertype_of` relationship type where each `physical_quantity_range` must have as `upper_bound` exactly one [`physical_quantity`][2].
- `lower_bound`: A `supertype_of` relationship type where each `physical_quantity_range` must have as `lower_bound` exactly one [`physical_quantity`][2].

## EXPRESS Specification

![Diagram 46](../diagrams/diagram_46.png)

### Schema

```
ENTITY physical_quantity_range
  SUBTYPE OF(physical_property_range);
    upper_bound : physical_quantity;
    lower_bound : physical_quantity;
END_ENTITY;
```

[1]: physical_property_range.md
[2]: physical_quantity.md
