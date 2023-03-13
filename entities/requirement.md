# Requirement

> A [`spatio_temporal_extent`][1] that is `part_of_plan` at least one [`plan`][2] and is `defined_by` exactly one [`requirement_specification`][3].

## Attributes

- `defined_by`: A `member_of` relationship type where a `requirement` is `defined_by` exactly one [`requirement_specification`][3].
- `part_of_plan`: A `part_of` relationship type where a `requirement` must be `part_of` one or more [`plan`][2].

## EXPRESS Specification

![Diagram 46](../diagrams/diagram_46.png)

### Schema

```
ENTITY requirement
  SUBTYPE OF(spatio_temporal_extent);
    defined_by   : SET [1:1] OF requirement_specification;
    part_of_plan : SET [1:?] OF plan;
END_ENTITY;
```

[1]: spatio_temporal_extent.md
[2]: requirement_specification.md
[3]: plan.md
