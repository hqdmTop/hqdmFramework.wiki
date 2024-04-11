# State of Physical Object

> A [`state`][1] that is a [`physical_object`][2] or a `temporal_part_of` a [`physical_object`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_physical_object` may be a `temporal_part_of` one or more [`physical_object`][2].
- `member_of`: A `member_of` relationship type where a `state_of_physical_object` may be a `member_of` one or more [`class_of_state_of_physical_object`][3].

## Subtypes

- [`participant`][4]
- [`physical_object`][2]
- [`state_of_amount_of_money`][5]
- [`state_of_biological_object`][6]
- [`state_of_functional_object`][7]
- [`state_of_ordinary_physical_object`][8]
- [`state_of_system_component`][9]

## EXPRESS Specification

![Diagram 7](../diagrams/diagram_07.png)

### Schema

```
ENTITY state_of_physical_object
  SUBTYPE OF(state);
    SELF\state.temporal_part_of : OPTIONAL SET [1:?] OF physical_object;
    SELF\state.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_physical_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_physical_object;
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
  ENTITY state_of_physical_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_physical_object;
END_ENTITY;
```

  </p>
</details>

[1]: state
[2]: physical_object
[3]: class_of_state_of_physical_object
[4]: participant
[5]: state_of_amount_of_money
[6]: state_of_biological_object
[7]: state_of_functional_object
[8]: state_of_ordinary_physical_object
[9]: state_of_system_component
