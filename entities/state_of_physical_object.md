---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_physical_object
name: state_of_physical_object
description: A [[state]] that is a [[physical_object]] or a `temporal_part_of` a [[physical_object]].
supertypes:
  - "[[state]]"
subtypes:
  - "[[participant]]"
  - "[[physical_object]]"
  - "[[state_of_amount_of_money]]"
  - "[[state_of_biological_object]]"
  - "[[state_of_functional_object]]"
  - "[[state_of_ordinary_physical_object]]"
  - "[[state_of_system_component]]"
temporal_part_of: "[[physical_object]]"
member_of: "[[class_of_state_of_physical_object]]"
category: state
aliases:
  - State of Physical Object
tags:
  - State
---

# State of Physical Object

> A [`state`][state] that is a [`physical_object`][physical_object] or a `temporal_part_of` a [`physical_object`][physical_object].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_physical_object` may be a `temporal_part_of` one or more [`physical_object`][physical_object].
- `member_of`: A `member_of` relationship type where a `state_of_physical_object` may be a `member_of` one or more [`class_of_state_of_physical_object`][class_of_state_of_physical_object].

## Subtypes

- [`participant`][participant]
- [`physical_object`][physical_object]
- [`state_of_amount_of_money`][state_of_amount_of_money]
- [`state_of_biological_object`][state_of_biological_object]
- [`state_of_functional_object`][state_of_functional_object]
- [`state_of_ordinary_physical_object`][state_of_ordinary_physical_object]
- [`state_of_system_component`][state_of_system_component]

## EXPRESS Specification

![Diagram 7](diagrams/diagram_07.png)

### Schema

```
ENTITY state_of_physical_object
  SUBTYPE OF(state);
    SELF\state.temporal_part_of : OPTIONAL SET [1:?] OF physical_object;
    SELF\state.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_physical_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_physical_object;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_physical_object;
END_ENTITY;
```

  </p>
</details>

[state]: state
[physical_object]: physical_object
[class_of_state_of_physical_object]: class_of_state_of_physical_object
[participant]: participant
[state_of_amount_of_money]: state_of_amount_of_money
[state_of_biological_object]: state_of_biological_object
[state_of_functional_object]: state_of_functional_object
[state_of_ordinary_physical_object]: state_of_ordinary_physical_object
[state_of_system_component]: state_of_system_component
