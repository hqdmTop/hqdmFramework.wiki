---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#function_
name: function_
description: A one-to-many [[relationship]].
supertypes:
  - "[[relationship]]"
subtypes:
  - "[[scale]]"
  - "[[unit_of_measure]]"
category: entity
aliases:
  - Function
---

# Function

> A one-to-many [`relationship`][relationship].

## Subtypes

- [`scale`][scale]
- [`unit_of_measure`][unit_of_measure]

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY function_
  SUBTYPE OF(relationship);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY function_;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY function_;
END_ENTITY;
```

  </p>
</details>

[relationship]: relationship
[scale]: scale
[unit_of_measure]: unit_of_measure
