---
fileClass: "[[HQDM Entity]]"
iri: https://hqdmtop.github.io/hqdm#requirement
name: requirement
description: A [[spatio_temporal_extent]] that is `part_of_plan` at least one [[plan]] and is `defined_by` exactly one [[requirement_specification]].
supertypes:
  - "[[spatio_temporal_extent]]"
defined_by: "[[requirement_specification]]"
part_of_plan: "[[plan]]"
category: entity
aliases:
  - Requirement
---

# Requirement

> A [`spatio_temporal_extent`][spatio_temporal_extent] that is `part_of_plan` at least one [`plan`][plan] and is `defined_by` exactly one [`requirement_specification`][requirement_specification].

## Attributes

- `defined_by`: A `member_of` relationship type where a `requirement` is `defined_by` exactly one [`requirement_specification`][requirement_specification].
- `part_of_plan`: A `part_of` relationship type where a `requirement` must be `part_of` one or more [`plan`][plan].

## EXPRESS Specification

![Diagram 46](diagrams/diagram_46.png)

### Schema

```
ENTITY requirement
  SUBTYPE OF(spatio_temporal_extent);
    defined_by   : SET [1:1] OF requirement_specification;
    part_of_plan : SET [1:?] OF plan;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY requirement;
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
  ENTITY requirement;
    defined_by             : SET [1:1] OF requirement_specification;
    part_of_plan           : SET [1:?] OF plan;
END_ENTITY;
```

  </p>
</details>

[spatio_temporal_extent]: spatio_temporal_extent
[plan]: plan
[requirement_specification]: requirement_specification
