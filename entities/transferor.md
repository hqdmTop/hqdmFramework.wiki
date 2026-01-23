---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#transferor
name: transferor
description: A [[state_of_party]] that is also a [[participant]] that is a `temporal_part_of` an [[owner]] that is a `participant_in` one or more [[transfer_of_ownership]].
supertypes:
  - "[[participant]]"
  - "[[state_of_party]]"
temporal_part_of: "[[owner]]"
participant_in: "[[transfer_of_ownership]]"
category: state
aliases:
  - Transferor
tags:
  - State
---

# Transferor

> A [`state_of_party`][state_of_party] that is also a [`participant`][participant] that is a `temporal_part_of` an [`owner`][owner] that is a `participant_in` one or more [`transfer_of_ownership`][transfer_of_ownership].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `transferor` is a `temporal_part_of` exactly one [`owner`][owner].
- `participant_in`: A `participant_in` relationship type where a `transferor` is `participant_in` one or more [`transfer_of_ownership`][transfer_of_ownership].

## EXPRESS Specification

![Diagram 36](diagrams/diagram_36.png)

### Schema

```
ENTITY transferor
  SUBTYPE OF(state_of_party, participant);
    SELF\state_of_party.temporal_part_of : OPTIONAL SET [1:1] OF owner;
    SELF\participant.participant_in      : SET [1:?] OF transfer_of_ownership;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY transferor;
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
  ENTITY transferor;
    temporal_part_of       : OPTIONAL SET [1:1] OF owner;
    participant_in         : SET [1:?] OF transfer_of_ownership;
END_ENTITY;
```

  </p>
</details>

[state_of_party]: state_of_party
[participant]: participant
[owner]: owner
[transfer_of_ownership]: transfer_of_ownership
