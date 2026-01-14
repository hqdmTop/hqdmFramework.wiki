---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_language_community
name: state_of_language_community
description: A [[state_of_organization]] that is a `temporal_part_of` a [[language_community]].
supertypes:
  - "[[state_of_organization]]"
subtypes:
  - "[[language_community]]"
  - "[[recognizing_language_community]]"
temporal_part_of: "[[language_community]]"
category: state
aliases:
  - State of Language Community
tags:
  - State
---

# State of Language Community

> A [`state_of_organization`][state_of_organization] that is a `temporal_part_of` a [`language_community`][language_community].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_language_community` may be a `temporal_part_of` one or more [`language_community`][language_community].

## Subtypes

- [`language_community`][language_community]
- [`recognizing_language_community`][recognizing_language_community]

## EXPRESS Specification

![Diagram 31](diagrams/diagram_31.png)

### Schema

```
ENTITY state_of_language_community
  SUBTYPE OF(state_of_organization);
    SELF\state_of_organization.temporal_part_of : OPTIONAL SET [1:?] OF language_community;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_language_community;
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
END_ENTITY;
```

  </p>
</details>

[state_of_organization]: state_of_organization
[language_community]: language_community
[recognizing_language_community]: recognizing_language_community
