# Physical Object

> An [`individual`][1] that consists of a distribution of matter and/or energy.

## Attributes

- `member_of`: A `member_of` relationship type where a `physical_object` may be a `member_of` one or more [`class_of_physical_object`][2].
- `member_of_kind`: A `member_of` relationship type where a `physical_object` may be a `member_of` one or more [`kind_of_physical_object`][3].

## Subtypes

- [`amount_of_money`][4]
- [`biological_object`][5]
- [`functional_object`][6]
- [`ordinary_physical_object`][7]
- [`system_component`][8]

## EXPRESS Specification

![Diagram 7](../diagrams/diagram_07.png)

### Schema

```
ENTITY physical_object
  SUBTYPE OF(individual, state_of_physical_object);
    SELF\individual.member_of      : OPTIONAL SET [1:?] OF class_of_physical_object;
    SELF\individual.member_of_kind : OPTIONAL SET [1:?] OF kind_of_physical_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY physical_object;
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
  ENTITY individual;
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
  ENTITY physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_physical_object;
    member_of_kind         : OPTIONAL SET [1:?] OF kind_of_physical_object;
END_ENTITY;
```

  </p>
</details>

[1]: individual
[2]: class_of_physical_object
[3]: kind_of_physical_object
[4]: amount_of_money
[5]: biological_object
[6]: functional_object
[7]: ordinary_physical_object
[8]: system_component
