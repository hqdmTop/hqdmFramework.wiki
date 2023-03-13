# Aggregation

> A [`relationship`][1] where the whole is at least the sum of the parts.

## Attributes

- `whole`: A relationship type where an `aggregation` has exactly one [`spatio_temporal_extent`][2] as the whole.
- `part`: A relationship type where an `aggregation` has exactly one [`spatio_temporal_extent`][2] as the part.

## EXPRESS Specification

![Diagram 4](../diagrams/diagram_04.png)

### Schema

```
ENTITY aggregation
  SUBTYPE OF(relationship);
    whole : spatio_temporal_extent;
    part  : spatio_temporal_extent;
END_ENTITY;
```

[1]: relationship.md
[2]: spatio_temporal_extent.md
