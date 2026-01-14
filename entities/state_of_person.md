---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_person
name: state_of_person
description: A [[state_of_biological_system]] and [[state_of_party]] that is a [[person]] or a `temporal_part_of` a [[person]].
supertypes:
  - "[[state_of_biological_system]]"
  - "[[state_of_party]]"
subtypes:
  - "[[employee]]"
  - "[[person_in_position]]"
  - "[[person]]"
temporal_part_of: "[[person]]"
member_of: "[[class_of_state_of_person]]"
category: state
aliases:
  - State of Person
tags:
  - State
---

# State of Person

> A [`state_of_biological_system`][state_of_biological_system] and [`state_of_party`][state_of_party] that is a [`person`][person] or a `temporal_part_of` a [`person`][person].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_person` may be a `temporal_part_of` one or more [`person`][person].
- `member_of`: A `member_of` relationship type where a `state_of_person` may be a `member_of` one or more [`class_of_state_of_person`][class_of_state_of_person].

## Subtypes

- [`employee`][employee]
- [`person`][person]
- [`person_in_position`][person_in_position]

## EXPRESS Specification

![Diagram 23](diagrams/diagram_23.png)

### Schema

```
ENTITY state_of_person
  SUBTYPE OF(state_of_biological_system, state_of_party);
    SELF\state_of_biological_system.temporal_part_of : OPTIONAL SET [1:?] OF person;
    SELF\state_of_biological_system.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_person;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_person;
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
  ENTITY state_of_ordinary_biological_object;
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
  ENTITY state_of_system;
  ENTITY state_of_biological_system;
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
  ENTITY state_of_system;
  ENTITY state_of_party;
    temporal_part_of       : OPTIONAL SET [1:?] OF party;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_party;
  ENTITY state_of_person;
    temporal_part_of       : OPTIONAL SET [1:?] OF person;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_person;
END_ENTITY;
```

  </p>
</details>

[state_of_biological_system]: state_of_biological_system
[state_of_party]: state_of_party
[person]: person
[class_of_state_of_person]: class_of_state_of_person
[employee]: employee
[person_in_position]: person_in_position
