# Price

> A [`class_of_amount_of_money`][1] that is the `consideration_by_class` in an [`offering`][2].

## EXPRESS Specification

![Diagram 44](../diagrams/diagram_44.png)

### Schema

```
ENTITY price
  SUBTYPE OF(class_of_amount_of_money);
END_ENTITY;
```

[1]: class_of_amount_of_money.md
[2]: offering.md
