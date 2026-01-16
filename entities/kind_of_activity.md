# Kind of Activity

> A [`class_of_activity`][1] all of whose members are of the same kind.

## Attributes

- `determines_by_class`: A relationship type where a `member_of` the `kind_of_activity` `determines` a `member_of` the [`class`][2].
- `references_by_class`: A relationship type where a `member_of` the `kind_of_activity` `references` a `member_of` the [`class`][2].
- `causes_by_class`: A relationship type where a `member_of` the `kind_of_activity` causes a `member_of` the [`class_of_event`][3].
- `consists_of_by_class`: A `consists_of_by_class` relationship type where a `member_of` a `kind_of_activity` has a `member_of` a [`role`][4] as a [`participant`][5].

## EXPRESS Specification

![Diagram 16](diagrams/diagram_16.png)

### Schema

```
ENTITY kind_of_activity
  SUBTYPE OF(class_of_activity, kind_of_individual);
    determines_by_class  : OPTIONAL SET [1:?] OF class;
    references_by_class  : OPTIONAL SET [1:?] OF class;
    causes_by_class      : OPTIONAL SET [1:?] OF class_of_event;
  INVERSE
    consists_of_by_class : SET [1:?] OF role FOR part_of_by_class;
END_ENTITY;
```

<details>
  <summary>
    Inheritance Graph
  </summary>
  <p>

```
ENTITY kind_of_activity;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_state;
  ENTITY class_of_individual;
  ENTITY thing;
    member__of            : OPTIONAL SET [1:?] OF class;
  ENTITY abstract_object;
  ENTITY class;
    member_of             : OPTIONAL SET [1:?] OF class_of_class;
    has_superclass        : OPTIONAL SET [1:?] OF class;
  ENTITY class_of_spatio_temporal_extent;
    member_of_            : OPTIONAL SET [1:?] OF class_of_class_of_spatio_temporal_extent;
    part__of_by_class     : OPTIONAL SET [1:?] OF class_of_spatio_temporal_extent;
  INVERSE
    consists__of_by_class : SET [1:?] OF class_of_spatio_temporal_extent FOR part__of_by_class;
  ENTITY class_of_state;
  ENTITY class_of_state_of_activity;
  ENTITY class_of_activity;
  ENTITY kind_of_activity;
    determines_by_class   : OPTIONAL SET [1:?] OF class;
    references_by_class   : OPTIONAL SET [1:?] OF class;
    causes_by_class       : OPTIONAL SET [1:?] OF class_of_event;
  INVERSE
    consists_of_by_class  : SET [1:?] OF role FOR part_of_by_class;
END_ENTITY;
```

  </p>
</details>

[1]: class_of_activity
[2]: class
[3]: class_of_event
[4]: role
[5]: participant
