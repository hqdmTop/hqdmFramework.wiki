```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    plan["plan"]
    requirement["requirement"]
    requirement_specification["requirement_specification"]
    class_of_state(["6,2 class_of_state"])

    physical_property_range["physical_property_range"]
    physical_property(["12,3 physical_property"])
    physical_quantity_range["physical_quantity_range"]
    physical_quantityA(["12,4 physical_quantity"])
    physical_quantityB(["12,4 physical_quantity"])

    link46_1(["46,1 (4,43)"]):::linkNode
    link46_2(["46,2 (11)"]):::linkNode
    link46_3(["46,3 (6)"]):::linkNode
    link46_4(["46,4 (4)"]):::linkNode

    physical_property_range ==>|supertype_of| physical_quantity_range

    requirement -->|"part_of_plan S[1:?]"| plan
    requirement -->|"defined_by S[1:1]"| requirement_specification
    requirement_specification -->|"intersection_of S[1:?]"| class_of_state
    physical_property_range -->|"ranges_over S[1:?]"| physical_property
    physical_quantity_range -->|"upper_bound"| physical_quantityA
    physical_quantity_range -->|"lower_bound"| physical_quantityB

    link46_1 --> requirement_specification
    link46_2 --> plan
    link46_3 --> physical_property_range
    link46_4 --> thing
```
