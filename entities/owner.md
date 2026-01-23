---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#owner
name: owner
description: A [[state_of_party]] that is also a [[participant]] that is a `participant_in` an [[ownership]].
supertypes:
  - "[[participant]]"
  - "[[state_of_party]]"
participant_in: "[[ownership]]"
category: state
aliases:
  - Owner
tags:
  - State
---

# Owner

> A [`state_of_party`][state_of_party] that is also a [`participant`][participant] that is a `participant_in` an [`ownership`][ownership].

## Attributes

- `participant_in`: A `participant_in` relationship type where an `owner` is a `participant_in` exactly one [`ownership`][ownership].

## EXPRESS Specification

![Diagram 35](diagrams/diagram_35.png)

### Schema

```
ENTITY owner
  SUBTYPE OF(state_of_party, participant);
    SELF\participant.participant_in : SET [1:1] OF ownership;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY owner;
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
  ENTITY owner;
    participant_in         : SET [1:1] OF ownership;
END_ENTITY;
```

  </p>
</details>

[state_of_party]: state_of_party
[participant]: participant
[ownership]: ownership
