---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#unit_of_measure
name: unit_of_measure
description: A plus one [[function_]] for a [[scale]].
supertypes:
  - "[[function_]]"
category: entity
aliases:
  - Unit of Measure
---

# Unit of Measure

> A plus one [`function_`][function_] for a [`scale`][scale].

## EXPRESS Specification

![Diagram 12](diagrams/diagram_12.png)

### Schema

```
ENTITY unit_of_measure
  SUBTYPE OF(function_);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY unit_of_measure;
  ENTITY thing;
    member__of : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY relationship;
    member_of  : OPTIONAL SET [1:?] OF class_of_relationship;
  ENTITY function_;
  ENTITY unit_of_measure;
END_ENTITY;
```

  </p>
</details>

[function_]: function_
[scale]: scale
