# Employment

> An [`association`][1] that consists of an [`employer`][2] and an [`employee`][3] where the [`employer`][2] pays the [`employee`][3] to work for them.

## Attributes

- `consists_of_participant`: A `consists_of_participant` relationship type where an employment consists of exactly one [`employer`][2].
- `consists_of_participant_`: A `consists_of_participant` relationship type where an employment consists of exactly one [`employee`][3].

## EXPRESS Specification

![Diagram 32](../diagrams/diagram_32.png)

### Schema

```
ENTITY employment
  SUBTYPE OF(association);
  INVERSE
    SELF\association.consists_of_participant : SET [1:1] OF employer FOR participant_in;
    consists_of_participant_                 : SET [1:1] OF employee FOR participant_in;
END_ENTITY;
```

[1]: association.md
[2]: employer.md
[3]: employee.md
