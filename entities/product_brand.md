# Product Brand

> A [`class_of_sales_product_instance`][1] that is a set of [`sales_product_instance`][2] sold under a brand name.

## EXPRESS Specification

![Diagram 43](../diagrams/diagram_43.png)

### Schema

```
ENTITY product_brand
  SUBTYPE OF(class_of_sales_product_instance);
END_ENTITY;
```

[1]: class_of_sales_product_instance.md
[2]: sales_product_instance.md
