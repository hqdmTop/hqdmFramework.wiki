# Class of Party

> A [`class_of_system`][1] that is [`party`][2] or any of its subtypes.

## EXPRESS Specification

![Diagram 30](../diagrams/diagram_30.png)

### Schema

```
ENTITY class_of_party
  SUBTYPE OF(class_of_system, class_of_state_of_party);
END_ENTITY;
```

[1]: class_of_system.md
[2]: party.md
