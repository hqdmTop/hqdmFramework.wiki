# Class of Possible World

> A [`class_of_individual`][1] that is also a [`class_of_period_of_time`][2] that is [`possible_world`][3] or any of its subsets.

## EXPRESS Specification

![Diagram 11](../diagrams/diagram_11.png)

### Schema

```
ENTITY class_of_possible_world
  SUBTYPE OF(class_of_individual, class_of_period_of_time);
END_ENTITY;
```

[1]: class_of_individual.md
[2]: class_of_period_of_time.md
[3]: possible_world.md
