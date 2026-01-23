---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#kind_of_association
name: kind_of_association
description: A [[class_of_association]] where all the members are of the same kind.
supertypes:
  - "[[class_of_association]]"
  - "[[kind_of_individual]]"
consists_of_by_class: "[[role]]"
category: kind
aliases:
  - Kind of Association
tags:
  - Class
  - Kind
---

# Kind of Association

> A [`class_of_association`][class_of_association] where all the members are of the same kind.

## Attributes

- `consists_of_by_class`: A `consists_of_by_class` relationship type where a `member_of` the `kind_of_association` has a `member_of` the [`role`][role] as a part.

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY kind_of_association
  SUBTYPE OF(class_of_association, kind_of_individual);
  INVERSE
    consists_of_by_class : SET [2:?] OF role FOR part_of_by_class_;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY kind_of_association;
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
  ENTITY class_of_state_of_association;
  ENTITY class_of_association;
  ENTITY kind_of_association;
  INVERSE
    consists_of_by_class  : SET [2:?] OF role FOR part_of_by_class_;
END_ENTITY;
```

  </p>
</details>

[class_of_association]: class_of_association
[role]: role
