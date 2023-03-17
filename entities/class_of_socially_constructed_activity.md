# Class of Socially Constructed Activity

> A [`class_of_socially_constructed_object`][1] and [`class_of_activity`][2] that is [`socially_constructed_activity`][3] or any of its subsets.

## Attributes

- `part_of_by_class`: A `part_of_by_class` where a `member_of` a `class_of_socially_constructed_activity` may be a `part_of` a `member_of` a [`class_of_reaching_agreement`][4].
- `part_of_by_class_`: A `part_of_by_class` relationship type where a `member_of` a `class_of_socially_constructed_activity` may be a `part_of` a `member_of` a [`class_of_agreement_execution`][5].

## Subtypes

- [`class_of_agreement_execution`][5]
- [`class_of_agreement_process`][6]
- [`class_of_offer`][7]
- [`class_of_reaching_agreement`][4]

## EXPRESS Specification

![Diagram 38](diagrams/diagram_38.png)

### Schema

```
ENTITY class_of_socially_constructed_activity
  SUBTYPE OF(class_of_activity, class_of_socially_constructed_object);
    part_of_by_class  : OPTIONAL SET [1:?] OF class_of_reaching_agreement;
    part_of_by_class_ : OPTIONAL SET [1:?] OF class_of_agreement_execution;
END_ENTITY;
```

[1]: class_of_socially_constructed_object
[2]: class_of_activity
[3]: socially_constructed_activity
[4]: class_of_reaching_agreement
[5]: class_of_agreement_execution
[6]: class_of_agreement_process
[7]: class_of_offer
