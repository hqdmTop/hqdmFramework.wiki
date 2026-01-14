---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_participant
name: class_of_participant
description: A [[class_of_state_of_physical_object]] that is [[participant]] or any of its subsets.
supertypes:
  - "[[class_of_state_of_physical_object]]"
subtypes:
  - "[[role]]"
category: class
aliases:
  - Class of Participant
tags:
  - Class
---

# Class of Participant

> A [`class_of_state_of_physical_object`][class_of_state_of_physical_object] that is [`participant`][participant] or any of its subsets.

## Subtypes

- [`role`][role]

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY class_of_participant
  SUBTYPE OF(class_of_state_of_physical_object);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_participant;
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
  ENTITY class_of_state_of_physical_object;
  ENTITY class_of_participant;
END_ENTITY;
```

  </p>
</details>

[class_of_state_of_physical_object]: class_of_state_of_physical_object
[participant]: participant
[role]: role
