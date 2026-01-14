---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_socially_constructed_activity
name: class_of_socially_constructed_activity
description: A [[class_of_socially_constructed_object]] and [[class_of_activity]] that is [[socially_constructed_activity]] or any of its subsets.
supertypes:
  - "[[class_of_activity]]"
  - "[[class_of_socially_constructed_object]]"
subtypes:
  - "[[class_of_agreement_execution]]"
  - "[[class_of_agreement_process]]"
  - "[[class_of_offer]]"
  - "[[class_of_reaching_agreement]]"
part_of_by_class: "[[class_of_reaching_agreement]]"
part_of_by_class_: "[[class_of_agreement_execution]]"
category: class
aliases:
  - Class of Socially Constructed Activity
tags:
  - Class
---

# Class of Socially Constructed Activity

> A [`class_of_socially_constructed_object`][class_of_socially_constructed_object] and [`class_of_activity`][class_of_activity] that is [`socially_constructed_activity`][socially_constructed_activity] or any of its subsets.

## Attributes

- `part_of_by_class`: A `part_of_by_class` where a `member_of` a `class_of_socially_constructed_activity` may be a `part_of` a `member_of` a [`class_of_reaching_agreement`][class_of_reaching_agreement].
- `part_of_by_class_`: A `part_of_by_class` relationship type where a `member_of` a `class_of_socially_constructed_activity` may be a `part_of` a `member_of` a [`class_of_agreement_execution`][class_of_agreement_execution].

## Subtypes

- [`class_of_agreement_execution`][class_of_agreement_execution]
- [`class_of_agreement_process`][class_of_agreement_process]
- [`class_of_offer`][class_of_offer]
- [`class_of_reaching_agreement`][class_of_reaching_agreement]

## EXPRESS Specification

![Diagram 38](diagrams/diagram_38.png)

### Schema

```
ENTITY class_of_socially_constructed_activity
  SUBTYPE OF(class_of_activity, class_of_socially_constructed_object);
    part_of_by_class  : OPTIONAL SET [1:?] OF class_of_reaching_agreement;
    part_of_by_class_ : OPTIONAL SET [1:?] OF class_of_agreement_execution;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_socially_constructed_activity;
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
  ENTITY class_of_state_of_activity;
  ENTITY class_of_activity;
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
  ENTITY class_of_socially_constructed_activity;
    part_of_by_class      : OPTIONAL SET [1:?] OF class_of_reaching_agreement;
    part_of_by_class_     : OPTIONAL SET [1:?] OF class_of_agreement_execution;
END_ENTITY;
```

  </p>
</details>

[class_of_socially_constructed_object]: class_of_socially_constructed_object
[class_of_activity]: class_of_activity
[socially_constructed_activity]: socially_constructed_activity
[class_of_reaching_agreement]: class_of_reaching_agreement
[class_of_agreement_execution]: class_of_agreement_execution
[class_of_agreement_process]: class_of_agreement_process
[class_of_offer]: class_of_offer
