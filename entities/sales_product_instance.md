# Sales Product Instance

> An [`ordinary_functional_object`][1] that is produced in order to be sold.

## Attributes

- `member_of`: A `member_of` relationship type where a `sales_product_instance` may be a `member_of` one or more [`class_of_sales_product_instance`][2].

## EXPRESS Specification

![Diagram 43](../diagrams/diagram_43.png)

### Schema

```
ENTITY sales_product_instance
  SUBTYPE OF(state_of_sales_product_instance, ordinary_functional_object);
    SELF\state_of_sales_product_instance.member_of : OPTIONAL SET [1:?] OF class_of_sales_product_instance;
END_ENTITY;
```

[1]: ordinary_functional_object.md
[2]: class_of_sales_product_instance.md
