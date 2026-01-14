```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    physical_property["physical_property"]
    physical_quantity["physical_quantity"]
    class_of_physical_property["class_of_physical_property"]
    class_of_physical_quantity["class_of_physical_quantity"]
    kind_of_physical_property["kind_of_physical_property"]
    kind_of_physical_quantity["kind_of_physical_quantity"]

    function_["function_"]
    scale["scale"]
    unit_of_measure["unit_of_measure"]
    identification_of_physical_quantity["identification_of_physical_quantity"]
    real@{shape: lin-rect, label: "REAL"}

    link12_1(["12,1 (4)"]):::linkNode
    link12_2(["12,2 (3)"]):::linkNode
    link12_3(["12,3 (6,46)"]):::linkNode
    link12_4(["12,4 (46)"]):::linkNode
    link12_5(["12,5 (45)"]):::linkNode

    physical_property ==>|supertype_of| physical_quantity
    class_of_physical_property ==>|supertype_of| class_of_physical_quantity
    class_of_physical_property ==>|supertype_of| kind_of_physical_property
    kind_of_physical_property ==>|supertype_of| kind_of_physical_quantity
    class_of_physical_quantity ==>|supertype_of| kind_of_physical_quantity

    function_ ==>|supertype_of| scale
    function_ ==>|supertype_of| unit_of_measure

    physical_property -.->|"(RT) member_of S[1:?]"| class_of_physical_property
    physical_property -->|"member_of_kind"| kind_of_physical_property
    physical_quantity -.->|"(RT) member_of S[1:?]"| class_of_physical_quantity
    physical_quantity -->|"(RT) member_of_kind"| kind_of_physical_quantity
    scale -->|"domain"| kind_of_physical_quantity
    scale -.->|"unit"| unit_of_measure
    identification_of_physical_quantity -->|"(RT) represented S[1:1]"| physical_quantity
    identification_of_physical_quantity -->|"uses"| scale
    identification_of_physical_quantity -->|"(RT) consists_of_by_class > value_ S[1:1]"| real

    link12_1 --> class_of_physical_property
    link12_2 --> function_
    link12_3 --> physical_property
    link12_4 --> physical_quantity
    link12_5 --> identification_of_physical_quantity
```
