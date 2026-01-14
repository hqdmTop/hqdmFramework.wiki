```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_biological_system_component["state_of_biological_system_component"]
    biological_system_component["biological_system_component"]
    in_place_biological_component["in_place_biological_component"]

    class_of_state_of_biological_system_component["class_of_state_of_biological_system_component"]
    class_of_biological_system_component["class_of_biological_system_component"]
    class_of_in_place_biological_component["class_of_in_place_biological_component"]
    kind_of_biological_system_component(["10,4 kind_of_biological_system_component"])

    biological_system(["22,1 biological_system"])

    link24_1(["24,1 (18,20)"]):::linkNode
    link24_2(["24,2 (19,21)"]):::linkNode
    link24_3(["24,3 (18,20)"]):::linkNode
    link24_4(["24,4 (18,20)"]):::linkNode
    link24_5(["24,5 (19,21)"]):::linkNode
    link24_6(["24,6 (18,20)"]):::linkNode

    state_of_biological_system_component ==>|supertype_of| biological_system_component
    state_of_biological_system_component ==>|supertype_of| in_place_biological_component

    class_of_state_of_biological_system_component ==>|supertype_of| class_of_biological_system_component
    class_of_state_of_biological_system_component ==>|supertype_of| class_of_biological_system_component
    class_of_biological_system_component ==>|supertype_of| kind_of_biological_system_component

    state_of_biological_system_component -.->|"(RT) member_of S[1:?]"| class_of_state_of_biological_system_component
    state_of_biological_system_component -.->|"(RT) member_of S[1:?]"| biological_system_component
    biological_system_component -.->|"(RT) member_of S[1:?]"| class_of_biological_system_component
    in_place_biological_component -.->|"(RT) member_of S[1:?]"| class_of_in_place_biological_component
    biological_system_component -->|"(RT) component_of S[1:1]"| biological_system

    link24_1 --> biological_system_component
    link24_2 --> class_of_in_place_biological_component
    link24_3 --> class_of_state_of_biological_system_component
    link24_4 --> class_of_biological_system_component
    link24_5 --> in_place_biological_component
    link24_6 --> state_of_biological_system_component
```
