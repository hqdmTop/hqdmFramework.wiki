---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_state_of_association
name: class_of_state_of_association
description: A [[class_of_state]] that is [[state_of_association]] or any of its subsets.
supertypes:
  - "[[class_of_state]]"
subtypes:
  - "[[class_of_association]]"
category: class
aliases:
  - Class of State of Association
tags:
  - Class
---

# Class of State of Association

> A [`class_of_state`][class_of_state] that is [`state_of_association`][state_of_association] or any of its subsets.

## Subtypes

- [`class_of_association`][class_of_association]

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY class_of_state_of_association
  SUBTYPE OF(class_of_state);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_state_of_association;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_state;
  ENTITY class_of_state_of_association;
END_ENTITY;
```

  </p>
</details>

[class_of_state]: class_of_state
[state_of_association]: state_of_association
[class_of_association]: class_of_association
