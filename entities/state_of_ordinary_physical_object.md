---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_ordinary_physical_object
name: state_of_ordinary_physical_object
description: A [[state_of_physical_object]] that is an [[ordinary_physical_object]] or a `temporal_part_of` one.
supertypes:
  - "[[state_of_physical_object]]"
subtypes:
  - "[[installed_object]]"
  - "[[ordinary_physical_object]]"
  - "[[state_of_ordinary_biological_object]]"
  - "[[state_of_ordinary_functional_object]]"
  - "[[state_of_system]]"
temporal_part_of: "[[ordinary_physical_object]]"
member_of: "[[class_of_state_of_ordinary_physical_object]]"
category: state
aliases:
  - State of Ordinary Physical Object
tags:
  - State
---

# State of Ordinary Physical Object

> A [`state_of_physical_object`][state_of_physical_object] that is an [`ordinary_physical_object`][ordinary_physical_object] or a `temporal_part_of` one.

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_ordinary_physical_object` may be a `temporal_part_of` one or more [`ordinary_physical_object`][ordinary_physical_object].
- `member_of`: A `member_of` relationship type where a `state_of_ordinary_physical_object` may be a `member_of` one or more [`class_of_state_of_ordinary_physical_object`][class_of_state_of_ordinary_physical_object].

## Subtypes

- [`installed_object`][installed_object]
- [`ordinary_physical_object`][ordinary_physical_object]
- [`state_of_ordinary_biological_object`][state_of_ordinary_biological_object]
- [`state_of_ordinary_functional_object`][state_of_ordinary_functional_object]
- [`state_of_system`][state_of_system]

## EXPRESS Specification

![Diagram 8](diagrams/diagram_08.png)

### Schema

```
ENTITY state_of_ordinary_physical_object
  SUBTYPE OF(state_of_physical_object);
    SELF\state_of_physical_object.temporal_part_of : OPTIONAL SET [1:?] OF ordinary_physical_object;
    SELF\state_of_physical_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_physical_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_ordinary_physical_object;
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
END_ENTITY;
```

  </p>
</details>

[state_of_physical_object]: state_of_physical_object
[ordinary_physical_object]: ordinary_physical_object
[class_of_state_of_ordinary_physical_object]: class_of_state_of_ordinary_physical_object
[installed_object]: installed_object
[state_of_ordinary_biological_object]: state_of_ordinary_biological_object
[state_of_ordinary_functional_object]: state_of_ordinary_functional_object
[state_of_system]: state_of_system
