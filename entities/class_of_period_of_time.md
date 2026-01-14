---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_period_of_time
name: class_of_period_of_time
description: A [[class_of_state]] that is [[period_of_time]] or any of its subsets.
supertypes:
  - "[[class_of_state]]"
subtypes:
  - "[[class_of_possible_world]]"
category: class
aliases:
  - Class of Period of Time
tags:
  - Class
---

# Class of Period of Time

> A [`class_of_state`][class_of_state] that is [`period_of_time`][period_of_time] or any of its subsets.

## Subtypes

- [`class_of_possible_world`][class_of_possible_world]

## EXPRESS Specification

![Diagram 11](diagrams/diagram_11.png)

### Schema

```
ENTITY class_of_period_of_time
  SUBTYPE OF(class_of_state);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_period_of_time;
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
  ENTITY class_of_period_of_time;
END_ENTITY;
```

  </p>
</details>

[class_of_state]: class_of_state
[period_of_time]: period_of_time
[class_of_possible_world]: class_of_possible_world
