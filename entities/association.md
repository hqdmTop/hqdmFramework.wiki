# Association

> An [`individual`][1] that `consists_of` the participants that are associated, and where the participants are `part_of` the same [`period_of_time`][2].

## Attributes

- `member_of`: A `member_of` relationship type where an `association` may be a `member_of` one or more [`class_of_association`][3].
- `member_of_kind`: A `member_of_kind` relationship type where each `association` is a `member_of` one or more [`kind_of_association`][4].
- `consists_of_participant`: A `consists_of` relationship type where each `association` consists of two or more [`participant`s][5].
  - Note: The cardinality constraint shows a minimum cardinality of one because this relationship will be retyped for particular participants in an association.

## EXPRESS Specification

![Diagram 13](../diagrams/diagram_13.png)

### Schema

```
ENTITY association
  SUBTYPE OF(individual, state_of_association);
    SELF\individual.member_of      : OPTIONAL SET [1:?] OF class_of_association;
    SELF\individual.member_of_kind : SET [1:?] OF kind_of_association;
  INVERSE
    consists_of_participant        : SET [1:?] OF participant FOR participant_in;
END_ENTITY;
```

[1]: individual.md
[2]: period_of_time.md
[3]: class_of_association.md
[4]: kind_of_association.md
[5]: participant.md
