# Class of Sales Product Instance

> A [`class_of_state_of_sales_product_instance`][1] that is also a [`class_of_ordinary_functional_object`][2] that is [`sales_product_instance`][3] or any of its subsets.

## EXPRESS Specification

![Diagram 43](../diagrams/diagram_43.png)

### Schema

```
ENTITY class_of_sales_product_instance
  SUBTYPE OF(class_of_state_of_sales_product_instance, class_of_ordinary_functional_object);
END_ENTITY;
```

[1]: class_of_state_of_sales_product_instance.md
[2]: class_of_ordinary_functional_object.md
[3]: sales_product_instance.md
