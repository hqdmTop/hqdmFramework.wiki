# Amount of Money

> A [`state_of_amount_of_money`][1], that is also a [`socially_constructed_object`][2], and a [`physical_object`][3] that is intended and accepted for use as a means of exchange.

## Attributes

- `member_of`: A `member_of` relationship type where an `amount_of_money` may be a `member_of` one or more [`class_of_amount_of_money`][4].
- `member_of_currency`: A `member_of` relationship type where an `amount_of_money` may be a `member_of` exactly one [`currency`][5].

## EXPRESS Specification

![Diagram 34](../diagrams/diagram_34.png)

### Schema

```
ENTITY amount_of_money
  SUBTYPE OF(state_of_amount_of_money, socially_constructed_object, physical_object);
    SELF\state_of_amount_of_money.member_of : OPTIONAL SET [1:?] OF class_of_amount_of_money;
    member_of_currency                      : OPTIONAL SET [1:1] OF currency;
END_ENTITY;
```

[1]: state_of_amount_of_money.md
[2]: socially_constructed_object.md
[3]: physical_object.md
[4]: class_of_amount_of_money.md
[5]: currenty.md
