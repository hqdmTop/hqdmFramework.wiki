---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#aggregation
name: aggregation
description: A [[relationship]] where the whole is at least the sum of the parts.
supertypes:
  - "[[relationship]]"
subtypes:
  - "[[composition]]"
whole: "[[spatio_temporal_extent]]"
part: "[[spatio_temporal_extent]]"
category: entity
aliases:
  - Aggregation
---

# Aggregation

> A [`relationship`][relationship] where the whole is at least the sum of the parts.

## Attributes

- `whole`: A relationship type where an `aggregation` has exactly one [`spatio_temporal_extent`][spatio_temporal_extent] as the whole.
- `part`: A relationship type where an `aggregation` has exactly one [`spatio_temporal_extent`][spatio_temporal_extent] as the part.

## Subtypes

- [`composition`][composition]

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

[relationship]: relationship
[spatio_temporal_extent]: spatio_temporal_extent
[composition]: composition
