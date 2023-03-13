# Requirement Specification

> A [`class_of_spatio_temporal_extent`][1] that is the intersection_of one or more [`class_of_state`][2].

## Attributes

- `intersection_of` : A `subtype_of` relationship type where each `requirement_specification` is the `intersection_of` one or more [`class_of_state`][2].
  - Note: The `requirement_specification` is a subtype of each of the related [`class_of_state`][2].

## EXPRESS Specification

![Diagram 46](../diagrams/diagram_46.png)

### Schema

```
ENTITY requirement_specification
  SUBTYPE OF(class_of_spatio_temporal_extent);
    intersection_of : SET [1:?] OF class_of_state;
END_ENTITY;
```

[1]: class_of_spatio_temporal_extent.md
[2]: class_of_state.md
