---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#class_of_state
name: class_of_state
description: A [[class_of_spatio_temporal_extent]] that is [[state]] or any of its subsets.
supertypes:
  - "[[class_of_spatio_temporal_extent]]"
subtypes:
  - "[[class_of_individual]]"
  - "[[class_of_period_of_time]]"
  - "[[class_of_state_of_activity]]"
  - "[[class_of_state_of_association]]"
  - "[[class_of_state_of_intentionally_constructed_object]]"
  - "[[class_of_state_of_physical_object]]"
  - "[[physical_property_range]]"
  - "[[physical_property]]"
category: class
aliases:
  - Class of State
tags:
  - Class
---

# Class of State

> A [`class_of_spatio_temporal_extent`][class_of_spatio_temporal_extent] that is [`state`][state] or any of its subsets.

## Subtypes

- [`class_of_individual`][class_of_individual]
- [`class_of_period_of_time`][class_of_period_of_time]
- [`class_of_state_of_activity`][class_of_state_of_activity]
- [`class_of_state_of_association`][class_of_state_of_association]
- [`class_of_state_of_intentionally_constructed_object`][class_of_state_of_intentionally_constructed_object]
- [`class_of_state_of_physical_object`][class_of_state_of_physical_object]
- [`physical_property`][physical_property]
- [`physical_property_range`][physical_property_range]

## EXPRESS Specification

![Diagram 6](diagrams/diagram_06.png)

### Schema

```
ENTITY class_of_state
  SUBTYPE OF(class_of_spatio_temporal_extent);
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY class_of_state;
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
END_ENTITY;
```

  </p>
</details>

[class_of_spatio_temporal_extent]: class_of_spatio_temporal_extent
[state]: state
[class_of_individual]: class_of_individual
[class_of_period_of_time]: class_of_period_of_time
[class_of_state_of_activity]: class_of_state_of_activity
[class_of_state_of_association]: class_of_state_of_association
[class_of_state_of_intentionally_constructed_object]: class_of_state_of_intentionally_constructed_object
[class_of_state_of_physical_object]: class_of_state_of_physical_object
[physical_property]: physical_property
[10]: physical_property_range
