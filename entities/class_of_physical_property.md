# Class of Physical Property

> A [`class_of_class_of_spatio_temporal_extent`][1] that is [`physical_property`][2] or any of its subsets.

## Subtypes

- [`class_of_physical_quantity`][3]
- [`kind_of_physical_property`][4]

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY class_of_physical_property
  SUBTYPE OF(class_of_class_of_spatio_temporal_extent);
END_ENTITY;
```

[1]: class_of_class_of_spatio_temporal_extent
[2]: physical_property
[3]: class_of_physical_quantity
[4]: kind_of_physical_property
