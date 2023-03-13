# Role

> A [`class_of_participant`][1] where each member participates in the same way in an [`activity`][2] or [`association`][3].

## Attributes

- `part_of_by_class`: A `part_of_by_class` where a `member_of` a `role` is a [`participant`][4] in a `member_of` a [`class_of_activity`][5].
- `part_of_by_class_`: A `part_of_by_class` where a `member_of` a `role` is a `part_of` a `member_of` the [`class`][6].

## EXPRESS Specification

![Diagram 16](../diagrams/diagram_16.png)

### Schema

```
ENTITY role
  SUBTYPE OF(class_of_participant);
    part_of_by_class  : OPTIONAL SET [1:?] OF kind_of_activity;
    part_of_by_class_ : OPTIONAL SET [1:?] OF kind_of_association;
END_ENTITY;
```

[1]: class_of_participant.md
[2]: activity.md
[3]: association.md
[4]: participant.md
[5]: class_of_activity.md
[6]: class.md
