# Participant in Activity or Association

> A SELECT where a [`participant`][1] may be a `participant_in` an [`activity`][2] or an [`association`][3].

## EXPRESS Specification

![Diagram 15](../diagrams/diagram_15.png)

### Schema

```
TYPE participant_in_activity_or_association = SELECT
  ( activity,
    association);
END_TYPE;
```

[1]: participant
[2]: activity
[3]: association
