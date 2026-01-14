---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_spatio_temporal_extent
name: class_of_spatio_temporal_extent
description: A [[class]] that is [[spatio_temporal_extent]] or any of its subsets.
supertypes:
  - "[[class]]"
subtypes:
  - "[[class_of_event]]"
  - "[[class_of_state]]"
  - "[[requirement_specification]]"
member_of_: "[[class_of_class_of_spatio_temporal_extent]]"
part__of_by_class: "[[class_of_spatio_temporal_extent]]"
part_of: "[[class_of_spatio_temporal_extent]]"
consists__of_by_class: "[[class_of_spatio_temporal_extent]]"
category: class
aliases:
  - Class of Spatio-Temporal Extent
tags:
  - Class
---

# Class of Spatio-Temporal Extent

> A [`class`][class] that is [`spatio_temporal_extent`][spatio_temporal_extent] or any of its subsets.

## Attributes

- `member_of_`: A `member_of` relationship type where a `class_of_spatio_temporal_extent` may be a member of one or more [`class_of_class_of_spatio_temporal_extent`][class_of_class_of_spatio_temporal_extent].
- `part__of_by_class`: A relationship type where a `member_of` a `class_of_spatio_temporal_extent` is `part_of` a `member_of` some `class_of_spatio_temporal_extent`.
- `consists__of_by_class`: An inverse `part__of_by_class` relationship type where a `member_of` one `class_of_spatio_temporal_extent` `consists_of` another `member_of` a `class_of_spatio_temporal_extent`.

## Subtypes

- [`class_of_event`][class_of_event]
- [`class_of_state`][class_of_state]
- [`requirement_specification`][requirement_specification]

## EXPRESS Specification

![Diagram 4](diagrams/diagram_04.png)

### Schema

```
ENTITY class_of_spatio_temporal_extent
  SUBTYPE OF(class);
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_socially_constructed_object;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_state;
  ENTITY class_of_individual;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_state;
  ENTITY class_of_state_of_intentionally_constructed_object;
  ENTITY class_of_intentionally_constructed_object;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_state;
  ENTITY class_of_state_of_intentionally_constructed_object;
  ENTITY class_of_state_of_socially_constructed_object;
  ENTITY class_of_socially_constructed_object;
END_ENTITY;
```

  </p>
</details>

[class]: class
[spatio_temporal_extent]: spatio_temporal_extent
[class_of_class_of_spatio_temporal_extent]: class_of_class_of_spatio_temporal_extent
[class_of_event]: class_of_event
[class_of_state]: class_of_state
[requirement_specification]: requirement_specification
