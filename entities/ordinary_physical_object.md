---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#ordinary_physical_object
name: ordinary_physical_object
description: A [[physical_object]] that does not survive changing all its parts at once.
supertypes:
  - "[[physical_object]]"
  - "[[state_of_ordinary_physical_object]]"
subtypes:
  - "[[ordinary_biological_object]]"
  - "[[ordinary_functional_object]]"
  - "[[system]]"
member_of: "[[class_of_ordinary_physical_object]]"
member_of_kind: "[[kind_of_ordinary_physical_object]]"
category: state
aliases:
  - Ordinary Physical Object
tags:
  - State
  - WholeLifeObject
---

# Ordinary Physical Object

> A [`physical_object`][physical_object] that does not survive changing all its parts at once.

## Attributes

- `member_of`: A `member_of` relationship type where an `ordinary_physical_object` may be a `member_of` one or more [`class_of_ordinary_physical_object`][class_of_ordinary_physical_object].
- member_of_kind: A `member_of_kind` relationship type where an `ordinary_physical_object` may be a `member_of` one or more [`kind_of_ordinary_physical_object`][kind_of_ordinary_physical_object].

## Subtypes

- [`ordinary_biological_object`][ordinary_biological_object]
- [`ordinary_functional_object`][ordinary_functional_object]
- [`system`][system]

## EXPRESS Specification

![Diagram 08](diagrams/diagram_08.png)

### Schema

```
ENTITY ordinary_physical_object
  SUBTYPE OF(physical_object, state_of_ordinary_physical_object);
    SELF\physical_object.member_of      : OPTIONAL SET [1:?] OF class_of_ordinary_physical_object;
    SELF\physical_object.member_of_kind : OPTIONAL SET [1:?] OF kind_of_ordinary_physical_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY ordinary_physical_object;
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
END_ENTITY;
```

  </p>
</details>

[physical_object]: physical_object
[class_of_ordinary_physical_object]: class_of_ordinary_physical_object
[kind_of_ordinary_physical_object]: kind_of_ordinary_physical_object
[ordinary_biological_object]: ordinary_biological_object
[ordinary_functional_object]: ordinary_functional_object
[system]: system
