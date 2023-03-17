# Offering

> A [`class_of_offer`][1] that is for a [`class_of_individual`][2], at a [`price`][3], by a [`party`][4], for a [`period_of_time`][5].

## Attributes

- `class_of_offered`: A relationship type where an `offering` has exactly one [`class_of_individual`][2] some `member_of` which is offered.
- `consideration_by_class`: A relationship type where an `offering` has exactly one [`price`][3] at which the `offering` is made.
- `offeror`: A relationship type where an `offering` has exactly one [`party`][4] who makes the `offering`.
- `period_offered`: A relationship that is exactly one [`period_of_time`][5] for which the `offering` is valid.

## Subtypes

- [`product_offering`][6]

## EXPRESS Specification

![Diagram 41](diagrams/diagram_41.png)

### Schema

```
ENTITY offering
  SUBTYPE OF(class_of_offer);
    class_of_offered       : class_of_individual;
    consideration_by_class : price;
    offeror                : party;
    period_offered         : period_of_time;
END_ENTITY;
```

[1]: class_of_offer
[2]: class_of_individual
[3]: price
[4]: party
[5]: period_of_time
[6]: product_offering
