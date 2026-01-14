```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_ordinary_functional_object["state_of_ordinary_functional_object"]
    state_of_functional_system(["28,1 state_of_functional_system"])
    installed_functional_system_component(["28,9 installed_functional_system_component"])
    state_of_sales_product_instance(["43,5 state_of_sales_product_instance"])

    ordinary_functional_object["ordinary_functional_object"]
    functional_system(["28,10 functional_system"])
    sales_product_instance(["43,4 sales_product_instance"])

    class_of_state_of_ordinary_functional_object["class_of_state_of_ordinary_functional_object"]
    class_of_state_of_functional_system(["28,4 class_of_state_of_functional_system"])
    class_of_state_of_functional_system_component(["28,7 class_of_state_of_functional_system_component"])
    class_of_state_of_sales_product_instance(["43,3 class_of_state_of_sales_product_instance"])

    class_of_ordinary_functional_object["class_of_ordinary_functional_object"]
    kind_of_ordinary_functional_object(["9,6 kind_of_ordinary_functional_object"])
    class_of_functional_system(["28,5 class_of_functional_system"])
    class_of_sales_product_instance(["43,2 class_of_sales_product_instance"])

    kind_of_ordinary_functional_object_(["9,6 kind_of_ordinary_functional_object"])

    link27_1(["27,1 (8,26)"]):::linkNode
    link27_2(["27,2 (8,26)"]):::linkNode
    link27_3(["27,3 (8,26)"]):::linkNode
    link27_4(["27,4 (8,26)"]):::linkNode

    state_of_ordinary_functional_object ==>|supertype_of| state_of_functional_system
    state_of_ordinary_functional_object ==>|supertype_of| installed_functional_system_component
    state_of_ordinary_functional_object ==>|supertype_of| state_of_sales_product_instance
    state_of_ordinary_functional_object ==>|supertype_of| ordinary_functional_object

    ordinary_functional_object ==>|supertype_of| functional_system
    ordinary_functional_object ==>|supertype_of| sales_product_instance

    class_of_state_of_ordinary_functional_object ==>|supertype_of| class_of_state_of_functional_system
    class_of_state_of_ordinary_functional_object ==>|supertype_of| class_of_state_of_functional_system_component
    class_of_state_of_ordinary_functional_object ==>|supertype_of| class_of_state_of_sales_product_instance
    class_of_state_of_ordinary_functional_object ==>|supertype_of| class_of_ordinary_functional_object

    class_of_ordinary_functional_object ==>|supertype_of| kind_of_ordinary_functional_object
    class_of_ordinary_functional_object ==>|supertype_of| class_of_functional_system
    class_of_ordinary_functional_object ==>|supertype_of| class_of_sales_product_instance

    state_of_ordinary_functional_object -.->|"(RT) member_of S[1:?]"| class_of_state_of_ordinary_functional_object
    state_of_ordinary_functional_object -.->|"(RT) temporal_part_of S[1:?]"| ordinary_functional_object
    ordinary_functional_object -.->|"(RT) member_of S[1:?]"| class_of_ordinary_functional_object
    ordinary_functional_object -.->|"(RT) member_of_kind S[1:?]"| kind_of_ordinary_functional_object_

    link27_1 --> state_of_ordinary_functional_object
    link27_2 --> ordinary_functional_object
    link27_3 --> class_of_state_of_ordinary_functional_object
    link27_4 --> class_of_ordinary_functional_object
```
