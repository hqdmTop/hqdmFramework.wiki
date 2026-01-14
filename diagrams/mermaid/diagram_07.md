```mermaid
---
config:
    layout: elk
---
graph LR
    classDef linkNode fill:#808080

    state_of_physical_object["state_of_physical_object"]
    participant(["15,1 participant"])
    state_of_amount_of_money(["34,2 state_of_amount_of_money"])
    state_of_ordinary_physical_object(["8,1 state_of_ordinary_physical_object"])
    state_of_system_component(["18,1 state_of_system_component"])
    state_of_functional_object(["26,1 state_of_functional_object"])
    state_of_biological_object(["20,2 state_of_biological_object"])

    physical_object["physical_object"]
    amount_of_money(["34,1 amount_of_money"])
    ordinary_physical_object(["8,2 ordinary_physical_object"])
    system_component(["18,2 system_component"])
    functional_object(["26,2 functional_object"])
    biological_object(["20,1 biological_object"])

    class_of_state_of_physical_object["class_of_state_of_physical_object"]
    class_of_participant(["16,6 class_of_participant"])
    class_of_state_of_amount_of_money(["34,4 class_of_state_of_amount_of_money"])
    class_of_state_of_ordinary_physical_object(["8,3 class_of_state_of_ordinary_physical_object"])
    class_of_state_of_system_component(["18,4 class_of_state_of_system_component"])
    class_of_state_of_functional_object(["26,3 class_of_state_of_functional_object"])
    class_of_state_of_biological_object(["20,3 class_of_state_of_biological_object"])

    class_of_physical_object["class_of_physical_object"]
    kind_of_physical_object(["9,2 kind_of_physical_object"])
    class_of_amount_of_money(["34,3 class_of_amount_of_money"])
    class_of_ordinary_physical_object(["8,4 class_of_ordinary_physical_object"])
    class_of_system_component(["18,3 class_of_system_component"])
    class_of_functional_object(["26,4 class_of_functional_object"])
    class_of_biological_object(["20,4 class_of_biological_object"])

    kind_of_physical_object_(["9,2 kind_of_physical_object"])

    link7_1(["7,1 (6)"]):::linkNode
    link7_2(["7,2 (6)"]):::linkNode
    link7_3(["7,3 (6)"]):::linkNode
    link7_4(["7,4 (6)"]):::linkNode

    state_of_physical_object ==>|supertype_of| participant
    state_of_physical_object ==>|supertype_of| state_of_amount_of_money
    state_of_physical_object ==>|supertype_of| state_of_ordinary_physical_object
    state_of_physical_object ==>|supertype_of| state_of_system_component
    state_of_physical_object ==>|supertype_of| state_of_functional_object
    state_of_physical_object ==>|supertype_of| state_of_biological_object
    state_of_physical_object ==>|supertype_of| physical_object

    physical_object ==>|supertype_of| amount_of_money
    physical_object ==>|supertype_of| ordinary_physical_object
    physical_object ==>|supertype_of| system_component
    physical_object ==>|supertype_of| functional_object
    physical_object ==>|supertype_of| biological_object

    class_of_state_of_physical_object ==>|supertype_of| class_of_participant
    class_of_state_of_physical_object ==>|supertype_of| class_of_state_of_amount_of_money
    class_of_state_of_physical_object ==>|supertype_of| class_of_state_of_ordinary_physical_object
    class_of_state_of_physical_object ==>|supertype_of| class_of_state_of_system_component
    class_of_state_of_physical_object ==>|supertype_of| class_of_state_of_functional_object
    class_of_state_of_physical_object ==>|supertype_of| class_of_state_of_biological_object
    class_of_state_of_physical_object ==>|supertype_of| class_of_physical_object

    class_of_physical_object ==>|supertype_of| kind_of_physical_object
    class_of_physical_object ==>|supertype_of| class_of_amount_of_money
    class_of_physical_object ==>|supertype_of| class_of_ordinary_physical_object
    class_of_physical_object ==>|supertype_of| class_of_system_component
    class_of_physical_object ==>|supertype_of| class_of_functional_object
    class_of_physical_object ==>|supertype_of| class_of_biological_object

    state_of_physical_object -.->|"temporal_part_of S[1:?]"| physical_object
    state_of_physical_object -.->|"(RT) member__of S[1:?]"| class_of_state_of_physical_object
    physical_object -.->|"(RT) member__of S[1:?]"| class_of_physical_object
    physical_object -.->|"member_of_kind S[1:?]"| kind_of_physical_object_

    link7_1 --> physical_object
    link7_2 --> state_of_physical_object
    link7_3 --> class_of_physical_object
    link7_4 --> class_of_state_of_physical_object
```
