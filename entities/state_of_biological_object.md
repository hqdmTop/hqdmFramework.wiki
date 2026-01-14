---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_biological_object
name: state_of_biological_object
description: A [[state_of_physical_object]] that is a [[biological_object]] or a `temporal_part_of` a [[biological_object]].
supertypes:
  - "[[state_of_physical_object]]"
subtypes:
  - "[[biological_object]]"
  - "[[state_of_biological_system_component]]"
  - "[[state_of_ordinary_biological_object]]"
temporal_part_of: "[[biological_object]]"
member_of: "[[class_of_biological_object]]"
category: state
aliases:
  - State of Biological Object
tags:
  - State
---

# State of Biological Object

> A [`state_of_physical_object`][state_of_physical_object] that is a [`biological_object`][biological_object] or a `temporal_part_of` a [`biological_object`][biological_object].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_biological_object` may be a `temporal_part_of` one or more [`biological_object`][biological_object].
- `member_of`: A `member_of` relationship type where a `state_of_biological_object` may be a `member_of` one or more [`class_of_biological_object`][class_of_biological_object].

## Subtypes

- [`biological_object`][biological_object]
- [`state_of_biological_system_component`][state_of_biological_system_component]
- [`state_of_ordinary_biological_object`][state_of_ordinary_biological_object]

## EXPRESS Specification

![Diagram 20](diagrams/diagram_20.png)

### Schema

```
ENTITY state_of_biological_object
  SUBTYPE OF(state_of_physical_object);
    SELF\state_of_physical_object.temporal_part_of : OPTIONAL SET [1:?] OF biological_object;
    SELF\state_of_physical_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_biological_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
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
  ENTITY state_of_biological_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF biological_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_biological_object;
END_ENTITY;
```

  </p>
</details>

[state_of_physical_object]: state_of_physical_object
[biological_object]: biological_object
[class_of_biological_object]: class_of_biological_object
[state_of_biological_system_component]: state_of_biological_system_component
[state_of_ordinary_biological_object]: state_of_ordinary_biological_object
