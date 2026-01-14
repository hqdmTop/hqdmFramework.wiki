---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#state_of_organization
name: state_of_organization
description: A [[state_of_party]] that is also a [[state_of_socially_constructed_object]] that is an [[organization]] or a `temporal_part_of` an [[organization]].
supertypes:
  - "[[state_of_party]]"
  - "[[state_of_socially_constructed_object]]"
subtypes:
  - "[[organization]]"
  - "[[state_of_language_community]]"
temporal_part_of: "[[organization]]"
member_of: "[[class_of_state_of_organization]]"
category: state
aliases:
  - State of Organization
tags:
  - State
---

# State of Organization

> A [`state_of_party`][state_of_party] that is also a [`state_of_socially_constructed_object`][state_of_socially_constructed_object] that is an [`organization`][organization] or a `temporal_part_of` an [`organization`][organization].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_organization` may be a `temporal_part_of` one or more [`organization`][organization].
- `member_of`: A `member_of` relationship type where a `state_of_organization` may be a `member_of` one or more [`class_of_state_of_organization`][class_of_state_of_organization].

## Subtypes

- [`organization`][organization]
- [`state_of_language_community`][state_of_language_community]

## EXPRESS Specification

![Diagram 31](diagrams/diagram_31.png)

### Schema

```
ENTITY state_of_organization
  SUBTYPE OF(state_of_party, state_of_socially_constructed_object);
    SELF\state_of_party.temporal_part_of : OPTIONAL SET [1:?] OF organization;
    SELF\state_of_party.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_organization;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_organization;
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
    temporal_part_of       : OPTIONAL SET [1:?] OF organization;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_organization;
END_ENTITY;
```

  </p>
</details>

[state_of_party]: state_of_party
[state_of_socially_constructed_object]: state_of_socially_constructed_object
[organization]: organization
[class_of_state_of_organization]: class_of_state_of_organization
[state_of_language_community]: state_of_language_community
