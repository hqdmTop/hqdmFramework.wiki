---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#biological_object
name: biological_object
description: A [[state_of_biological_object]] that is also a [[physical_object]] that sustains itself and reproduces.
supertypes:
  - "[[physical_object]]"
  - "[[state_of_biological_object]]"
subtypes:
  - "[[biological_system_component]]"
  - "[[ordinary_biological_object]]"
member_of: "[[class_of_biological_object]]"
member_of_kind: "[[kind_of_biological_object]]"
category: state
aliases:
  - Biological Object
tags:
  - State
  - WholeLifeObject
---

# Biological Object

> A [`state_of_biological_object`][state_of_biological_object] that is also a [`physical_object`][physical_object] that sustains itself and reproduces.

## Attributes

- `member_of`: A `member_of` relationship type where a `biological_object` may be a `member_of` one or more [`class_of_biological_object`][class_of_biological_object].
- `member_of_kind`: A `member_of` relationship type where a `biological_object` may be a `member_of` one or more [`kind_of_biological_object`][kind_of_biological_object].

## Subtypes

- [`biological_system_component`][biological_system_component]
- [`ordinary_biological_object`][ordinary_biological_object]

## EXPRESS Specification

![Diagram 20](diagrams/diagram_20.png)

### Schema

```
ENTITY biological_object
  SUBTYPE OF(state_of_biological_object, physical_object);
    SELF\state_of_biological_object.member_of : OPTIONAL SET [1:?] OF class_of_biological_object;
    SELF\physical_object.member_of_kind       : OPTIONAL SET [1:?] OF kind_of_biological_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY biological_object;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF biological_object;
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
    member_of              : OPTIONAL SET [1:?] OF class_of_physical_object;
  ENTITY biological_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_biological_object;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_biological_object;
END_ENTITY;
```

  </p>
</details>

[state_of_biological_object]: state_of_biological_object
[physical_object]: physical_object
[class_of_biological_object]: class_of_biological_object
[kind_of_biological_object]: kind_of_biological_object
[biological_system_component]: biological_system_component
[ordinary_biological_object]: ordinary_biological_object
