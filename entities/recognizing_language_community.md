---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#recognizing_language_community
name: recognizing_language_community
description: A [[state_of_language_community]] that recognizes what a [[pattern]] is intended to represent.
supertypes:
  - "[[participant]]"
  - "[[state_of_language_community]]"
participant_in: "[[representation_by_sign]]"
category: state
aliases:
  - Recognizing Language Community
tags:
  - State
---

# Recognizing Language Community

> A [`state_of_language_community`][state_of_language_community] that recognizes what a [`pattern`][pattern] is intended to represent.

## Attributes

- `participant_in`: A `participant_in` relationship type where a `recognizing_language_community` is a `participant_in` one or more [`representation_by_sign`][representation_by_sign].

## EXPRESS Specification

![Diagram 45](diagrams/diagram_45.png)

### Schema

```
ENTITY recognizing_language_community
  SUBTYPE OF(state_of_language_community, participant);
    SELF\participant.participant_in : OPTIONAL SET [1:?] OF representation_by_sign;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY recognizing_language_community;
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
  ENTITY state_of_intentionally_constructed_object;
  ENTITY state_of_socially_constructed_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_socially_constructed_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF socially_constructed_object;
  ENTITY state_of_organization;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_organization;
  ENTITY state_of_language_community;
    temporal_part_of       : OPTIONAL SET [1:?] OF language_community;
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
  ENTITY recognizing_language_community;
    participant_in         : OPTIONAL SET [1:?] OF representation_by_sign;
END_ENTITY;
```

  </p>
</details>

[state_of_language_community]: state_of_language_community
[pattern]: pattern
[representation_by_sign]: representation_by_sign
