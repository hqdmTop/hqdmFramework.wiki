```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_sales_product_instance["state_of_sales_product_instance"]
    sales_product_instance["sales_product_instance"]
    class_of_state_of_sales_product_instance["class_of_state_of_sales_product_instance"]
    class_of_sales_product_instance["class_of_sales_product_instance"]
    product_brand["product_brand"]
    sales_product["sales_product"]
    sales_product_version["sales_product_version"]
    requirement_specification(["46,1 requirement_specification"])

    link43_1(["43,1 (44)"]):::linkNode
    link43_2(["43,2 (27)"]):::linkNode
    link43_3(["43,3 (27)"]):::linkNode
    link43_4(["43,4 (27)"]):::linkNode
    link43_5(["43,5 (27)"]):::linkNode

    state_of_sales_product_instance ==>|supertype_of| sales_product_instance
    class_of_state_of_sales_product_instance ==>|supertype_of| class_of_sales_product_instance

    class_of_sales_product_instance ==>|supertype_of| product_brand
    class_of_sales_product_instance ==>|supertype_of| sales_product
    class_of_sales_product_instance ==>|supertype_of| sales_product_version

    state_of_sales_product_instance -.->|"(RT) member_of S[1:?]"| class_of_state_of_sales_product_instance
    state_of_sales_product_instance -.->|"(RT) temporal_part_of S[1:?]"| sales_product_instance
    sales_product_instance -.->|"(RT) member_of S[1:?]"| class_of_sales_product_instance
    sales_product -.->|"sold_under S[1:1]"| product_brand
    sales_product -.->|"meets_specification S[1:?]"| requirement_specification
    sales_product_version -.->|"sold_as S[1:1]"| sales_product
    sales_product_version -.->|"successor"| sales_product_version

    link43_1 --> sales_product
    link43_2 --> class_of_sales_product_instance
    link43_3 --> class_of_state_of_sales_product_instance
    link43_4 --> sales_product_instance
    link43_5 --> state_of_sales_product_instance
```
