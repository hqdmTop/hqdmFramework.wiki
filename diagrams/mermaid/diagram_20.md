```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_biological_object["state_of_biological_object"]
    state_of_ordinary_biological_object(["21,1 state_of_ordinary_biological_object"])
    state_of_biological_system_component(["24,6 state_of_biological_system_component"])

    biological_object["biological_object"]
    ordinary_biological_object(["21,2 ordinary_biological_object"])
    biological_system_component(["24,1 biological_system_component"])

    class_of_state_of_biological_object["class_of_state_of_biological_object"]
    class_of_state_of_ordinary_biological_object(["21,4 class_of_state_of_ordinary_biological_object"])
    class_of_state_of_biological_system_component(["24,3 class_of_state_of_biological_system_component"])

    class_of_biological_object["class_of_biological_object"]
    kind_of_biological_object(["9,8 kind_of_biological_object"])
    class_of_ordinary_biological_object(["21,3 class_of_ordinary_biological_object"])
    class_of_biological_system_component(["24,4 class_of_biological_system_component"])

    kind_of_biological_object_(["9,8 kind_of_biological_object"])

    link20_1(["20,1 (7)"]):::linkNode
    link20_2(["20,2 (7)"]):::linkNode
    link20_3(["20,3 (7)"]):::linkNode
    link20_4(["20,4 (7)"]):::linkNode

    state_of_biological_object ==>|supertype_of| state_of_ordinary_biological_object
    state_of_biological_object ==>|supertype_of| state_of_biological_system_component
    state_of_biological_object ==>|supertype_of| biological_object

    biological_object ==>|supertype_of| ordinary_biological_object
    biological_object ==>|supertype_of| biological_system_component

    class_of_state_of_biological_object ==>|supertype_of| class_of_state_of_ordinary_biological_object
    class_of_state_of_biological_object ==>|supertype_of| class_of_state_of_biological_system_component
    class_of_state_of_biological_object ==>|supertype_of| class_of_biological_object

    class_of_biological_object ==>|supertype_of| kind_of_biological_object
    class_of_biological_object ==>|supertype_of| class_of_ordinary_biological_object
    class_of_biological_object ==>|supertype_of| class_of_biological_system_component

    state_of_biological_object -.->|"(RT) member_of S[1:?]"| class_of_state_of_biological_object
    state_of_biological_object -.->|"(RT) temporal_part_of S[1:?]"| biological_object
    biological_object -.->|"(RT) member_of S[1:?]"| class_of_biological_object
    biological_object -.->|"(RT) member_of_kind S[1:?]"| kind_of_biological_object_

    link20_1 --> biological_object
    link20_2 --> state_of_biological_object
    link20_3 --> class_of_state_of_biological_object
    link20_4 --> class_of_biological_object
```
