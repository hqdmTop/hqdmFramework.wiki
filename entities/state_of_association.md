# State of Association

> A [`state`][1] that is an [`association`][2] or a `temporal_part_of` an [`association`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_association` may be a `temporal_part_of` one or more [`association`][2].
- `member_of`: A `member_of` relationship type where a `state_of_association` may be a `member_of` one or more [`class_of_state_of_association`][3].

## Subtypes

- [`association`][2]

## EXPRESS Specification

![Diagram 13](../diagrams/diagram_13.png)

### Schema

```
ENTITY state_of_association
  SUBTYPE OF(state);
    SELF\state.temporal_part_of : OPTIONAL SET [1:?] OF association;
    SELF\state.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_association;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_association;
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
  ENTITY state_of_association;
    temporal_part_of       : OPTIONAL SET [1:?] OF association;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_association;
END_ENTITY;
```

  </p>
</details>

[1]: state
[2]: association
[3]: class_of_state_of_association
