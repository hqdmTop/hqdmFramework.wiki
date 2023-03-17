# Class of Participant

> A [`class_of_state_of_physical_object`][1] that is [`participant`][2] or any of its subsets.

## Subtypes

- [`role`][3]

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY class_of_participant
  SUBTYPE OF(class_of_state_of_physical_object);
END_ENTITY;
```

[1]: class_of_state_of_physical_object
[2]: participant
[3]: role
