---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#temporal_composition
name: temporal_composition
description: A [[composition]] where the part is the entire whole spatially, but part of the whole temporally.
supertypes:
  - "[[composition]]"
category: entity
aliases:
  - Temporal Composition
---

# Temporal Composition

> A [`composition`][composition] where the part is the entire whole spatially, but part of the whole temporally.

## EXPRESS Specification

![Diagram 4](diagrams/diagram_04.png)

### Schema

```
ENTITY temporal_composition
  SUBTYPE OF(composition);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY temporal_composition;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY aggregation;
    whole      : spatio_temporal_extent;
    part       : spatio_temporal_extent;
  ENTITY composition;
  ENTITY temporal_composition;
END_ENTITY;
```

  </p>
</details>

[composition]: composition
