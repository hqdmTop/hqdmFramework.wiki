# Participant in Activity or Association

> A SELECT where a [`participant`][1] may be a `participant_in` an [`activity`][2] or an [`association`][3].

## EXPRESS Specification

```
TYPE participant_in_activity_or_association = SELECT
  ( activity,
    association);
END_TYPE;
```

[1]: ../entities/participant.md
[2]: ../entities/activity.md
[3]: ../entities/association.md
