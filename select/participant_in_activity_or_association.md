# Participant in Activity or Association

> A SELECT where a [`participant`][participant] may be a `participant_in` an [`activity`][activity] or an [`association`][association].

## EXPRESS Specification

![Diagram 15](diagrams/mermaid/diagram_15.md)

### Schema

```
TYPE participant_in_activity_or_association = SELECT
  ( activity,
    association);
END_TYPE;
```

[participant]: participant
[activity]: activity
[association]: association
