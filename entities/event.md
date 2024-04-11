# Event

> A [`spatio_temporal_extent`][1] that has zero temporal thickness and may bound some [`spatio_temporal_extent`][1].

## Attributes

- `member_of`: A `member_of` relationship type where an event may be a `member_of` one or more [`class_of_event`][2].

## Subtypes

- [`beginning_of_ownership`][3]
- [`ending_of_ownership`][4]
- [`point_in_time`][5]

## EXPRESS Specification

![Diagram 5](../diagrams/diagram_05.png)

### Schema

```
ENTITY event
  SUBTYPE OF(spatio_temporal_extent);
    SELF\spatio_temporal_extent.member_of : OPTIONAL SET [1:?] OF class_of_event;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY event;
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
  ENTITY event;
    member_of              : OPTIONAL SET [1:?] OF class_of_event;
END_ENTITY;
```

  </p>
</details>

[1]: spatio_temporal_extent
[2]: class_of_event
[3]: beginning_of_ownership
[4]: ending_of_ownership
[5]: point_in_time
