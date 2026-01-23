---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#asset
name: asset
description: A [[state_of_physical_object]] that is also a [[participant]] that is the `participant_in` an [[ownership]] that is owned.
supertypes:
  - "[[participant]]"
subtypes:
  - "[[money_asset]]"
participant_in: "[[ownership]]"
category: state
aliases:
  - Asset
tags:
  - State
---

# Asset

> A [`state_of_physical_object`][state_of_physical_object] that is also a [`participant`][participant] that is the `participant_in` an [`ownership`][ownership] that is owned.

## Attributes

- `participant_in`: A `participant_in` relationship type where an `asset` is a `participant_in` exactly one [`ownership`][ownership].

## Subtypes

- [`money_asset`][money_asset]

## EXPRESS Specification

![Diagram 35](diagrams/diagram_35.png)

### Schema

```
ENTITY asset
  SUBTYPE OF(participant);
    SELF\participant.participant_in : SET [1:1] OF ownership;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY asset;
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
  ENTITY participant;
    member_of              : OPTIONAL SET [1:?] OF class_of_participant;
    member_of_kind         : SET [1:?] OF role;
  ENTITY asset;
    participant_in         : SET [1:1] OF ownership;
END_ENTITY;
```

  </p>
</details>

[state_of_physical_object]: state_of_physical_object
[participant]: participant
[ownership]: ownership
[money_asset]: money_asset
