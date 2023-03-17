# Acceptance of Offer

> A [`socially_constructed_activity`][1] that is the acceptance of an offer as `part_of` an [`agree_contract`][2].

## Attributes

- `references`: A `references` relationship type where an `acceptance_of_offer` references exactly one [`offer`][3] that is accepted.
- `part_of`: A `part_of` relationship type where an `acceptance_of_offer` is `part_of` just one [`agree_contract`][2].

## Subtypes

- [`acceptance_of_offer_for_goods`][4]

## EXPRESS Specification

![Diagram 41](diagrams/diagram_41.png)

### Schema

```
ENTITY acceptance_of_offer
  SUBTYPE OF (socially_constructed_activity);
   SELF\activity.references                   : SET [1:1] OF offer;
   SELF\socially_constructed_activity.part_of : SET [1:1] OF agree_contract;
END_ENTITY;
```

[1]: socially_constructed_activity
[2]: agree_contract
[3]: offer
[4]: acceptance_of_offer_for_goods
