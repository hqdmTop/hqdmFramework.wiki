# Class of Activity

> A [`class_of_individual`][1] and a [`class_of_state_of_activity`][2] that is [`activity`][3] or any of its possible subsets.

## EXPRESS Specification

![Diagram 16](../diagrams/diagram_16.png)

### Schema

```
ENTITY class_of_activity
  SUBTYPE OF(class_of_individual, class_of_state_of_activity);
END_ENTITY;
```

[1]: class_of_individual.md
[2]: class_of_state_of_activity.md
[3]: activity.md
