---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#thing
name: thing
description: Anything that exists, real or imagined.
subtypes:
  - "[[abstract_object]]"
  - "[[spatio_temporal_extent]]"
member__of: "[[class]]"
category: entity
aliases:
  - Thing
---

# Thing

> Anything that exists, real or imagined.

## Attributes

- `member__of`: A relationship type where a `thing` may be a member of one or more [`class`][class].
  - Note: This relationship is the same as the entity type [`classification`][classification].

## Subtypes

- [`abstract_object`][abstract_object]
- [`spatio_temporal_extent`][spatio_temporal_extent]

## EXPRESS Specification

![Diagram 1](diagrams/diagram_01.png)

### Schema

```
ENTITY thing
  SUPERTYPE OF (ONEOF(spatio_temporal_extent, abstract_object));
    member__of : OPTIONAL SET [1:?] OF class;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY thing;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
END_ENTITY;
```

  </p>
</details>

[class]: class
[abstract_object]: abstract_object
[spatio_temporal_extent]: spatio_temporal_extent
[classification]: classification
