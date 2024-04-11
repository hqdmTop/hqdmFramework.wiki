# State of Ordinary Functional Object

> Any [`state_of_functional_object`][1] that is also a [`state_of_ordinary_physical_object`][2].

## Attributes

- `temporal_part_of`: A `temporal_part_of` relationship type where a `state_of_ordinary_functional_object` may be a temporal part of one or more [`ordinary_functional_object`][3].
- `member_of`: A `member_of` relationship type where a `state_of_ordinary_functional_object` may be a `member_of` one or more [`class_of_state_of_ordinary_functional_object`][4].

## Subtypes

- [`installed_functional_system_component`][5]
- [`ordinary_functional_object`][3]
- [`state_of_functional_system`][6]
- [`state_of_sales_product_instance`][7]

## EXPRESS Specification

![Diagram 27](../diagrams/diagram_27.png)

### Schema

```
ENTITY state_of_ordinary_functional_object
  SUBTYPE OF(state_of_functional_object, state_of_ordinary_physical_object);
    SELF\state_of_functional_object.temporal_part_of : OPTIONAL SET [1:?] OF ordinary_functional_object;
    SELF\state_of_functional_object.member_of        : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_functional_object;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY state_of_ordinary_functional_object;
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
  ENTITY state_of_intentionally_constructed_object;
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
  ENTITY state_of_functional_object;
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
  ENTITY state_of_ordinary_physical_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_physical_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_physical_object;
  ENTITY state_of_ordinary_functional_object;
    temporal_part_of       : OPTIONAL SET [1:?] OF ordinary_functional_object;
    member_of              : OPTIONAL SET [1:?] OF class_of_state_of_ordinary_functional_object;
END_ENTITY;
```

  </p>
</details>

[1]: state_of_functional_object
[2]: state_of_ordinary_physical_object
[3]: ordinary_functional_object
[4]: class_of_state_of_ordinary_functional_object
[5]: installed_functional_system_component
[6]: state_of_functional_system
[7]: state_of_sales_product_instance
