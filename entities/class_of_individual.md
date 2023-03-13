# Class of Individual

> A [`class_of_state`][1] that is [`individual`][2] or any of its subsets.

Note: Only classes that necessarily apply to an [`individual`][2] for the whole of its life are valid members. Others are members of [`class_of_state`][1] and apply to the [`state`][3] that is the [`individual`][2] for the period of time that the class applies for.

## EXPRESS Specification

![Diagram 6](../diagrams/diagram_06.png)

### Schema

```
ENTITY class_of_individual
  SUBTYPE OF(class_of_state);
END_ENTITY;
```

[1]: class_of_state.md
[2]: individual.md
[3]: state.md
