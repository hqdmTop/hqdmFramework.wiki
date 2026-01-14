---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#composition
name: composition
description: An [[aggregation]] where the whole is an arrangement of the parts that results in emergent properties.
supertypes:
  - "[[aggregation]]"
subtypes:
  - "[[temporal_composition]]"
category: entity
aliases:
  - Composition
---

# Composition

> An [`aggregation`][aggregation] where the whole is an arrangement of the parts that results in emergent properties.

## Subtypes

- [`temporal_composition`][temporal_composition]

## EXPRESS Specification

![Diagram 4](diagrams/diagram_04.png)

### Schema

```
ENTITY composition
  SUBTYPE OF(aggregation);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY composition;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY aggregation;
    whole      : spatio_temporal_extent;
    part       : spatio_temporal_extent;
  ENTITY composition;
END_ENTITY;
```

  </p>
</details>

[aggregation]: aggregation
[temporal_composition]: temporal_composition
