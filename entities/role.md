---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#role
name: role
description: A [[class_of_participant]] where each member participates in the same way in an [[activity]] or [[association]].
supertypes:
  - "[[class_of_participant]]"
part_of_by_class: "[[kind_of_activity]]"
part_of_by_class_: "[[kind_of_association]]"
category: class
aliases:
  - Role
tags:
  - Class
---

# Role

> A [`class_of_participant`][class_of_participant] where each member participates in the same way in an [`activity`][activity] or [`association`][association].

## Attributes

- `part_of_by_class`: A `part_of_by_class` where a `member_of` a `role` is a [`participant`][participant] in a `member_of` a [`class_of_activity`][class_of_activity].
- `part_of_by_class_`: A `part_of_by_class` where a `member_of` a `role` is a `part_of` a `member_of` the [`class`][class].

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY role
  SUBTYPE OF(class_of_participant);
    part_of_by_class  : OPTIONAL SET [1:?] OF kind_of_activity;
    part_of_by_class_ : OPTIONAL SET [1:?] OF kind_of_association;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY role;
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
  ENTITY role;
    part_of_by_class      : OPTIONAL SET [1:?] OF kind_of_activity;
    part_of_by_class_     : OPTIONAL SET [1:?] OF kind_of_association;
END_ENTITY;
```

  </p>
</details>

[class_of_participant]: class_of_participant
[activity]: activity
[association]: association
[participant]: participant
[class_of_activity]: class_of_activity
[class]: class
