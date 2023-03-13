# Kind of Activity

> A [`class_of_activity`][1] all of whose members are of the same kind.

## Attributes

- `determines_by_class`: A relationship type where a `member_of` the `kind_of_activity` `determines` a `member_of` the [`class`][2].
- `references_by_class`: A relationship type where a `member_of` the `kind_of_activity` `references` a `member_of` the [`class`][2].
- `causes_by_class`: A relationship type where a `member_of` the `kind_of_activity` causes a `member_of` the [`class_of_event`][3].
- `consists_of_by_class`: A `consists_of_by_class` relationship type where a `member_of` a `kind_of_activity` has a `member_of` a [`role`][4] as a [`participant`][5].

## EXPRESS Specification

![Diagram 16](../diagrams/diagram_16.png)

### Schema

```
ENTITY kind_of_activity
  SUBTYPE OF(class_of_activity);
    determines_by_class  : OPTIONAL SET [1:?] OF class;
    references_by_class  : OPTIONAL SET [1:?] OF class;
    causes_by_class      : OPTIONAL SET [1:?] OF class_of_event;
  INVERSE
    consists_of_by_class : SET [1:?] OF role FOR part_of_by_class;
END_ENTITY;
```

[1]: class_of_activity.md
[2]: class.md
[3]: class_of_event.md
[4]: role.md
[5]: participant.md
