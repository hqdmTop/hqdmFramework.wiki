# Sales Product Version

> A [`class_of_sales_product_instance`][1] that is the customer facing specification of a version of a [`sales_product`][2].

## Attributes

- `sold_as`: A specialization where the `sales_product_version` may be sold as a [`sales_product`][2].
- `successor`: A relationship type where a `sales_product_version` may have exactly one `successor`.

## EXPRESS Specification

![Diagram 43](../diagrams/diagram_43.png)

### Schema

```
ENTITY sales_product_version
  SUBTYPE OF(class_of_sales_product_instance);
    sold_as   : OPTIONAL SET [1:1] OF sales_product;
    successor : OPTIONAL sales_product_version;
END_ENTITY;
```

[1]: class_of_sales_product_instance.md
[2]: sales_product.md
