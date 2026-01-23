---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#ordinary_biological_object
name: ordinary_biological_object
description: A [[state_of_ordinary_biological_object]], a [[biological_object]], and an [[ordinary_physical_object]] that is a [[biological_object]] that does not survive the replacement of all of its parts.
supertypes:
  - "[[biological_object]]"
  - "[[ordinary_physical_object]]"
  - "[[state_of_ordinary_biological_object]]"
subtypes:
  - "[[biological_system]]"
member_of: "[[class_of_ordinary_biological_object]]"
member_of_kind: "[[kind_of_ordinary_biological_object]]"
category: state
aliases:
  - Ordinary Biological Object
tags:
  - State
  - WholeLifeObject
---

# Ordinary Biological Object

> A [`state_of_ordinary_biological_object`][state_of_ordinary_biological_object], a [`biological_object`][biological_object], and an [`ordinary_physical_object`][ordinary_physical_object] that is a [`biological_object`][biological_object] that does not survive the replacement of all of its parts.

## Attributes

- `member_of`: A `member_of` relationship type where an `ordinary_biological_object` may be a `member_of` one or more [`class_of_ordinary_biological_object`][class_of_ordinary_biological_object].
- `member_of_kind`: A `member_of` relationship type where an `ordinary_biological_object` may be a `member_of` one or more [`kind_of_ordinary_biological_object`][kind_of_ordinary_biological_object].

## Subtypes

- [`biological_system`][biological_system]

## EXPRESS Specification

![Diagram 21](diagrams/diagram_21.png)

### Schema

```
ENTITY ordinary_biological_object
  SUBTYPE OF(state_of_ordinary_biological_object, biological_object, ordinary_physical_object);
    SELF\state_of_ordinary_biological_object.member_of : OPTIONAL SET [1:?] OF class_of_ordinary_biological_object;
    SELF\biological_object.member_of_kind              : OPTIONAL SET [1:?] OF kind_of_ordinary_biological_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY ordinary_biological_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_biological_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_ordinary_physical_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_physical_object;
  ENTITY state_of_ordinary_biological_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_biological_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_biological_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY individual;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY physical_object;
  ENTITY biological_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_biological_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY individual;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY physical_object;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_physical_object;
  ENTITY state_of_ordinary_physical_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_physical_object;
  ENTITY ordinary_physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_ordinary_physical_object;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_ordinary_physical_object;
  ENTITY ordinary_biological_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_ordinary_biological_object;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_ordinary_biological_object;
END_ENTITY;
```

  </p>
</details>

[state_of_ordinary_biological_object]: state_of_ordinary_biological_object
[biological_object]: biological_object
[ordinary_physical_object]: ordinary_physical_object
[class_of_ordinary_biological_object]: class_of_ordinary_biological_object
[kind_of_ordinary_biological_object]: kind_of_ordinary_biological_object
[biological_system]: biological_system
