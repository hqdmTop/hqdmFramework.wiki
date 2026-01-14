---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_possible_world
name: class_of_possible_world
description: A [[class_of_individual]] that is also a [[class_of_period_of_time]] that is [[possible_world]] or any of its subsets.
supertypes:
  - "[[class_of_individual]]"
  - "[[class_of_period_of_time]]"
category: class
aliases:
  - Class of Possible World
tags:
  - Class
---

# Class of Possible World

> A [`class_of_individual`][class_of_individual] that is also a [`class_of_period_of_time`][class_of_period_of_time] that is [`possible_world`][possible_world] or any of its subsets.

## EXPRESS Specification

![Diagram 11](diagrams/diagram_11.png)

### Schema

```
ENTITY class_of_possible_world
  SUBTYPE OF(class_of_individual, class_of_period_of_time);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_possible_world;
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
  ENTITY class_of_individual;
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
  ENTITY class_of_possible_world;
END_ENTITY;
```

  </p>
</details>

[class_of_individual]: class_of_individual
[class_of_period_of_time]: class_of_period_of_time
[possible_world]: possible_world
