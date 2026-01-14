---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_state_of_socially_constructed_activity
name: class_of_state_of_socially_constructed_activity
description: A [[class_of_state_of_socially_constructed_object]] that is [[state_of_socially_constructed_activity]] or any of its subsets.
supertypes:
  - "[[class_of_state_of_activity]]"
  - "[[class_of_state_of_socially_constructed_object]]"
category: class
aliases:
  - Class of State of Socially Constructed Activity
tags:
  - Class
---

# Class of State of Socially Constructed Activity

> A [`class_of_state_of_socially_constructed_object`][class_of_state_of_socially_constructed_object] that is [`state_of_socially_constructed_activity`][state_of_socially_constructed_activity] or any of its subsets.

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY class_of_state_of_socially_constructed_activity
  SUBTYPE OF(class_of_state_of_socially_constructed_object, class_of_state_of_activity);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_state_of_socially_constructed_activity;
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
  ENTITY class_of_state_of_intentionally_constructed_object;
  ENTITY class_of_state_of_socially_constructed_object;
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
  ENTITY class_of_state_of_activity;
  ENTITY class_of_state_of_socially_constructed_activity;
END_ENTITY;
```

  </p>
</details>

[class_of_state_of_socially_constructed_object]: class_of_state_of_socially_constructed_object
[state_of_socially_constructed_activity]: state_of_socially_constructed_activity
