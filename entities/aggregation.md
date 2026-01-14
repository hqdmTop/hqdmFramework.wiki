# Aggregation

> A [`relationship`][1] where the whole is at least the sum of the parts.

## Attributes

- `whole`: A relationship type where an `aggregation` has exactly one [`spatio_temporal_extent`][2] as the whole.
- `part`: A relationship type where an `aggregation` has exactly one [`spatio_temporal_extent`][2] as the part.

## Subtypes

- [`composition`][3]

## EXPRESS Specification

![Diagram 4](diagrams/diagram_04.png)

### Schema

```
ENTITY aggregation
  SUBTYPE OF(relationship);
    whole : spatio_temporal_extent;
    part  : spatio_temporal_extent;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY aggregation;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY aggregation;
    whole      : spatio_temporal_extent;
    part       : spatio_temporal_extent;
END_ENTITY;
```

  </p>
</details>

[1]: relationship
[2]: spatio_temporal_extent
[3]: composition
