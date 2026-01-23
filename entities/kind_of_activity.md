---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#kind_of_activity
name: kind_of_activity
description: A [[class_of_activity]] all of whose members are of the same kind.
supertypes:
  - "[[class_of_activity]]"
  - "[[kind_of_individual]]"
determines_by_class: "[[class]]"
references_by_class: "[[class]]"
causes_by_class: "[[class_of_event]]"
consists_of_by_class: "[[role]]"
category: kind
aliases:
  - Kind of Activity
tags:
  - Class
  - Kind
---

# Kind of Activity

> A [`class_of_activity`][class_of_activity] all of whose members are of the same kind.

## Attributes

- `determines_by_class`: A relationship type where a `member_of` the `kind_of_activity` `determines` a `member_of` the [`class`][class].
- `references_by_class`: A relationship type where a `member_of` the `kind_of_activity` `references` a `member_of` the [`class`][class].
- `causes_by_class`: A relationship type where a `member_of` the `kind_of_activity` causes a `member_of` the [`class_of_event`][class_of_event].
- `consists_of_by_class`: A `consists_of_by_class` relationship type where a `member_of` a `kind_of_activity` has a `member_of` a [`role`][role] as a [`participant`][participant].

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY kind_of_activity
  SUBTYPE OF(class_of_activity, kind_of_individual);
    determines_by_class  : OPTIONAL SET [1:?] OF class;
    references_by_class  : OPTIONAL SET [1:?] OF class;
    causes_by_class      : OPTIONAL SET [1:?] OF class_of_event;
  INVERSE
    consists_of_by_class : SET [1:?] OF role FOR part_of_by_class;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY kind_of_activity;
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
  ENTITY class_of_state_of_activity;
  ENTITY class_of_activity;
  ENTITY kind_of_activity;
    determines_by_class   : OPTIONAL SET [1:?] OF class;
    references_by_class   : OPTIONAL SET [1:?] OF class;
    causes_by_class       : OPTIONAL SET [1:?] OF class_of_event;
  INVERSE
    consists_of_by_class  : SET [1:?] OF role FOR part_of_by_class;
END_ENTITY;
```

  </p>
</details>

[class_of_activity]: class_of_activity
[class]: class
[class_of_event]: class_of_event
[role]: role
[participant]: participant
