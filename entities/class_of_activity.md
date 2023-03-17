# Class of Activity

> A [`class_of_individual`][1] and a [`class_of_state_of_activity`][2] that is [`activity`][3] or any of its possible subsets.

## Subtypes

- [`class_of_socially_constructed_activity`][4]
- [`kind_of_activity`][5]

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY class_of_activity
  SUBTYPE OF(class_of_individual, class_of_state_of_activity);
END_ENTITY;
```

[1]: class_of_individual
[2]: class_of_state_of_activity
[3]: activity
[4]: class_of_socially_constructed_activity
[5]: kind_of_activity
