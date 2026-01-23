---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#transferee
name: transferee
description: A [[state_of_party]] and [[participant]] receiving ownership in a [[transfer_of_ownership]].
supertypes:
  - "[[participant]]"
  - "[[state_of_party]]"
participant_in: "[[transfer_of_ownership]]"
category: state
aliases:
  - Transferee
tags:
  - State
---

# Transferee

> A [`state_of_party`][state_of_party] and [`participant`][participant] receiving ownership in a [`transfer_of_ownership`][transfer_of_ownership].

## Attributes

- `participant_in`: A `participant_in` relationship type where a `transferee` is a `participant_in` one or more [`transfer_of_ownership`][transfer_of_ownership].

## EXPRESS Specification

![Diagram 36](diagrams/diagram_36.png)

### Schema

```
ENTITY transferee
  SUBTYPE OF(state_of_party, participant);
    SELF\participant.participant_in : SET [1:?] OF transfer_of_ownership;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY transferee;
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
  ENTITY participant;
    member_of              : OPTIONAL SET [1:?] OF class_of_participant;
    member_of_kind         : SET [1:?] OF role;
  ENTITY transferee;
    participant_in         : SET [1:?] OF transfer_of_ownership;
END_ENTITY;
```

  </p>
</details>

[state_of_party]: state_of_party
[participant]: participant
[transfer_of_ownership]: transfer_of_ownership
