# Physical Property Range

> A [`class_of_state`][1] where each member of the set is a member of a [`physical_property`][2] within the range.

Note: The `physical_property_range` is a supertype of each [`physical_property`][2] in the range.

## Attributes

- `ranges_over`: A `supertype_of` relationship type where the members of each [`physical_property`][2] in the `physical_property_range` are members of the `physical_property_range`.

## Subtypes

- [`physical_quantity_range`][3]

## EXPRESS Specification

![Diagram 46](diagrams/diagram_46.png)

### Schema

```
ENTITY physical_property_range
  SUBTYPE OF(class_of_state);
    ranges_over : SET [1:?] OF physical_property;
END_ENTITY;
```

[1]: class_of_state
[2]: physical_property
[3]: physical_quantity_range
