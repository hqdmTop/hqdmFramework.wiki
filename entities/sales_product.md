# Sales Product

> A [`class_of_sales_product_instance`][1] that is a set of [`sales_product_instance`][2] sold under the same product name.

## Attributes

- `sold_under`: A specialization where the `sales_product` is sold under a [`product_brand`][3].
- `meets_specification`: A `subclass_of` relationship type where when a `sales_product` `meets_specification` of a [`requirement_specification`][4], each `member_of` a `sales_product` is a `member_of` the [`requirement_specification`][4].

## EXPRESS Specification

![Diagram 43](../diagrams/diagram_43.png)

### Schema

```
ENTITY sales_product
  SUBTYPE OF(class_of_sales_product_instance);
    sold_under          : OPTIONAL SET [1:1] OF product_brand;
    meets_specification : OPTIONAL SET [1:?] OF requirement_specification;
END_ENTITY;
```

[1]: class_of_sales_product_instance.md
[2]: sales_product_instance.md
[3]: product_brand.md
[4]: requirement_specification.md
