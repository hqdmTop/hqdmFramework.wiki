# Product Offering

> An [`offering`][1] that is for a [`sales_product`][2].

## Attributes

- `class_of_offered`: A `class_of_offered` relationship type where a `member_of` a [`sales_product`][2] is offered.

## EXPRESS Specification

![Diagram 44](../diagrams/diagram_44.png)

### Schema

```
ENTITY product_offering
  SUBTYPE OF(offering);
    SELF\offering.class_of_offered : sales_product;
END_ENTITY;
```

[1]: offering.md
[2]: sales_product.md
