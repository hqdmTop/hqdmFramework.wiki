---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#spatio_temporal_extent
name: spatio_temporal_extent
description: A [[thing]] that exists in time and space.
supertypes:
  - "[[thing]]"
subtypes:
  - "[[event]]"
  - "[[requirement]]"
  - "[[state]]"
part__of: "[[spatio_temporal_extent]]"
beginning: "[[event]]"
ending: "[[event]]"
part_of_possible_world: "[[possible_world]]"
member_of: "[[class_of_spatio_temporal_extent]]"
temporal__part_of: "[[spatio_temporal_extent]]"
aggregated_into: "[[spatio_temporal_extent]]"
consists__of: "[[spatio_temporal_extent]]"
category: entity
aliases:
  - Spatio-Temporal Extent
---

# Spatio-Temporal Extent

> A [`thing`][thing] that exists in time and space.

## Attributes

- `part__of`: An `aggregated_into` relationship type where a `spatio_temporal_extent` may be part of another and the whole has emergent properties and is more than just the sum of its parts.
  - Note: This relationship has the same meaning but is a different representation of the [`composition`][composition] entity type.
- `beginning`: A `part_of` relationship type where a `spatio_temporal_extent` has exactly one [`event`][event] that is its `beginning`.
- `ending`: A `part_of` relationship type where a `spatio_temporal_extent` has exactly one [`event`][event] that is its `ending`.
- `part_of_possible_world`: A `part_of` relationship type where a `spatio_temporal_extent` may be `part_of` one or more [`possible_world`][possible_world].
  - Note: The relationship is optional because a [`possible_world`][possible_world] is not `part_of` any other `spatio_temporal_extent`.
- `member_of`: A `member_of` relationship type where a `spatio_temporal_extent` is a `member_of` a [`class_of_spatio_temporal_extent`][class_of_spatio_temporal_extent].
- `temporal__part_of`: A `part_of` relationship type where a `spatio_temporal_extent` may be a temporal part of one or more other `spatio_temporal_extent`.
  - Note: this is [`temporal_composition`][temporal_composition] represented as a relationship instead of an entity type.
- `aggregated_into`: A relationship type where a `spatio_temporal_extent` may be aggregated into one or more others.
  - Note: This has the same meaning as, but different representation to, the [`aggregation`][aggregation] entity type.
- `consists__of`: A relationship type where a `spatio_temporal_extent` may consist of one or more others.
  - Note: This is the inverse of `part__of`.

## Subtypes

- [`event`][event]
- [`requirement`][requirement]
- [`state`][state]

## EXPRESS Specification

![Diagram 4](diagrams/diagram_04.png)

### Schema

```
ENTITY spatio_temporal_extent
  SUBTYPE OF(thing);
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    member_of              : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY spatio_temporal_extent;
  ENTITY thing;
    member__of             : OPTIONAL SET [1:?] OF class;
  ENTITY spatio_temporal_extent;
    part__of               : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    beginning              : OPTIONAL event;
    ending                 : OPTIONAL event;
    part_of_possible_world : SET [1:?] OF possible_world;
    member_of              : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
    temporal__part_of      : OPTIONAL SET [1:?] OF spatio_temporal_extent;
    aggregated_into        : OPTIONAL SET [1:?] OF spatio_temporal_extent;
  INVERSE
    consists__of           : SET OF spatio_temporal_extent FOR part__of;
END_ENTITY;
```

  </p>
</details>

[thing]: thing
[composition]: composition
[event]: event
[possible_world]: possible_world
[class_of_spatio_temporal_extent]: class_of_spatio_temporal_extent
[temporal_composition]: temporal_composition
[aggregation]: aggregation
[requirement]: requirement
[state]: state
