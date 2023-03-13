# Individual

> A [`spatio_temporal_extent`][1] that is not a proper `temporal_part_of` any other [`individual`][2] of the same kind.

Note: In standard mereology a spatio-temporal extent is a part of itself. Parts of an individual excluding itself are called proper parts.

## Attributes

- `member_of`: A `member_of_` relationship type where an individual may be a `member_of` one or more [`class_of_individual`][3].
- `member_of_kind`: A `member_of` relationship type where an individual may be a `member_of` one or more [`kind_of_individual`][4].

## EXPRESS Specification

![Diagram 6](../diagrams/diagram_06.png)

### Schema

```
ENTITY individual
  SUBTYPE OF(state);
    SELF\state.member_of : OPTIONAL SET [1:?] OF class_of_individual;
    member_of_kind       : OPTIONAL SET [1:?] OF kind_of_individual;
END_ENTITY;
```

[1]: spatio_temporal_extent.md
[2]: individual.md
[3]: class_of_individual.md
[4]: kind_of_individual.md
