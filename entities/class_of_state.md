# Class of State

> A [`class_of_spatio_temporal_extent`][1] that is [`state`][2] or any of its subsets.

## Subtypes

- [`class_of_individual`][3]
- [`class_of_period_of_time`][4]
- [`class_of_state_of_activity`][5]
- [`class_of_state_of_association`][6]
- [`class_of_state_of_intentionally_constructed_object`][7]
- [`class_of_state_of_physical_object`][8]
- [`physical_property`][9]
- [`physical_property_range`][10]

## EXPRESS Specification

![Diagram 6](diagrams/diagram_06.png)

### Schema

```
ENTITY class_of_state
  SUBTYPE OF(class_of_spatio_temporal_extent);
END_ENTITY;
```

[1]: class_of_spatio_temporal_extent
[2]: state
[3]: class_of_individual
[4]: class_of_period_of_time
[5]: class_of_state_of_association
[6]: class_of_state_of_association
[7]: class_of_state_of_intentionally_constructed_object
[8]: class_of_state_of_physical_object
[9]: physical_property
[10]: physical_property_range
