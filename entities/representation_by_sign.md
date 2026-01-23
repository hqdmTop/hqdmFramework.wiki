---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#representation_by_sign
name: representation_by_sign
description: An [[association]] of a [[sign]] and a [[recognizing_language_community]] that recognizes the [[sign]] as representing some [[thing]].
supertypes:
  - "[[association]]"
represented: "[[thing]]"
member_of: "[[class_of_representation]]"
member_of_: "[[representation_by_pattern]]"
consists_of_: "[[recognizing_language_community]]"
consists_of: "[[sign]]"
category: state
aliases:
  - Representation by Sign
tags:
  - State
  - WholeLifeObject
---

# Representation by Sign

> An [`association`][association] of a [`sign`][sign] and a [`recognizing_language_community`][recognizing_language_community] that recognizes the [`sign`][sign] as representing some [`thing`][thing].

## Attributes

- `represents`: A relationship type where a `representation_by_sign` `represents` one or more [`thing`][thing].
- `member_of`: A `member_of` relationship type where the `representation_by_sign` may be a `member_of` one or more [`class_of_representation`][class_of_representation].
- `member_of_`: A `member_of` relationship type where the `representation_by_sign` must be a `member_of` exactly one [`representation_by_pattern`][representation_by_pattern].
- `consists_of_`: A `consists_of` relationship type where a `representation_by_sign` consists of one or more [`recognizing_language_community`][recognizing_language_community].
- `consists_of`: A `consists_of` relationship type where one or more [`sign`][sign] is used in the `representation_by_sign`.

## EXPRESS Specification

![Diagram 45](diagrams/diagram_45.png)

### Schema

```
ENTITY representation_by_sign
  SUBTYPE OF(association);
    represents                 : SET [1:?] OF thing;
    SELF\association.member_of : OPTIONAL SET [1:?] OF class_of_representation;
    member_of_                 : SET [1:1] OF representation_by_pattern;
  INVERSE
    consists_of_               : SET [1:?] OF recognizing_language_community FOR participant_in;
    consists_of                : SET [1:?] OF sign FOR participant_in;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY representation_by_sign;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY individual;
  ENTITY thing;
    member__of              : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of                : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning               : OPTIONAL event;
    ending                  : OPTIONAL event;
    part_of_possible_world  : SET [1:?] OF possible_world;
    temporal__part_of       : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into         : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of            : SET OF spatio_temporal_extent FOR part__of;
  ENTITY state;
  ENTITY state_of_association;
    temporal_part_of        : OPTIONAL SET [1:?] OF association;
    member_of               : OPTIONAL SET [1:?] OF class_of_state_of_association;
  ENTITY association;
    member_of_kind          : SET [1:?] OF kind_of_association;
  INVERSE
    consists_of_participant : SET [1:?] OF participant FOR participant_in;
  ENTITY representation_by_sign;
    represents              : SET [1:?] OF thing;
    member_of               : OPTIONAL SET [1:?] OF class_of_representation;
    member_of_              : SET [1:1] OF representation_by_pattern;
  INVERSE
    consists_of_            : SET [1:?] OF recognizing_language_community FOR participant_in;
    consists_of             : SET [1:?] OF sign FOR participant_in;
END_ENTITY;
```

  </p>
</details>

[association]: association
[sign]: sign
[recognizing_language_community]: recognizing_language_community
[thing]: thing
[class_of_representation]: class_of_representation
[representation_by_pattern]: representation_by_pattern
