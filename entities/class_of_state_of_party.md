---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_state_of_party
name: class_of_state_of_party
description: A [[class_of_state_of_system]] that is [[state_of_party]] or any of its subtypes.
supertypes:
  - "[[class_of_state_of_system]]"
subtypes:
  - "[[class_of_party]]"
  - "[[class_of_state_of_organization]]"
  - "[[class_of_state_of_person]]"
category: class
aliases:
  - Class of State of Party
tags:
  - Class
---

# Class of State of Party

> A [`class_of_state_of_system`][class_of_state_of_system] that is [`state_of_party`][state_of_party] or any of its subtypes.

## Subtypes

- [`class_of_party`][class_of_party]
- [`class_of_state_of_organization`][class_of_state_of_organization]
- [`class_of_state_of_person`][class_of_state_of_person]

## EXPRESS Specification

![Diagram 30](diagrams/diagram_30.png)

### Schema

```
ENTITY class_of_state_of_party
  SUBTYPE OF(class_of_state_of_system);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_state_of_party;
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
  ENTITY class_of_state_of_ordinary_physical_object;
  ENTITY class_of_state_of_system;
  ENTITY class_of_state_of_party;
END_ENTITY;
```

  </p>
</details>

[class_of_state_of_system]: class_of_state_of_system
[state_of_party]: state_of_party
[class_of_party]: class_of_party
[class_of_state_of_organization]: class_of_state_of_organization
[class_of_state_of_person]: class_of_state_of_person
