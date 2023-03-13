# Currency

> A [`class_of_amount_of_money`][1] that is the subset of [`amount_of_money`][2] that has as members all the money issued by an issuing authority.

## EXPRESS Specification

![Diagram 34](../diagrams/diagram_34.png)

### Schema

```
ENTITY currency
  SUBTYPE OF(class_of_amount_of_money);
END_ENTITY;
```

[1]: class_of_amount_of_money.md
[2]: amount_of_money.md
