```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_ordinary_biological_object["state_of_ordinary_biological_object"]
    state_of_biological_system(["22,2 state_of_biological_system"])
    in_place_biological_component(["24,5 in_place_biological_component"])

    ordinary_biological_object["ordinary_biological_object"]
    biological_system(["22,1 biological_system"])

    class_of_state_of_ordinary_biological_object["class_of_state_of_ordinary_biological_object"]
    class_of_state_of_biological_system(["22,3 class_of_state_of_biological_system"])
    class_of_in_place_biological_component(["24,2 class_of_in_place_biological_component"])

    class_of_ordinary_biological_object["class_of_ordinary_biological_object"]
    kind_of_ordinary_biological_object(["9,9 kind_of_ordinary_biological_object"])
    class_of_biological_system(["22,4 class_of_biological_system"])

    kind_of_ordinary_biological_object_(["9,9 kind_of_ordinary_biological_object"])

    link21_1(["21,1 (8,20)"]):::linkNode
    link21_2(["21,2 (8,20)"]):::linkNode
    link21_3(["21,3 (8,20)"]):::linkNode
    link21_4(["21,4 (8,20)"]):::linkNode

    state_of_ordinary_biological_object ==>|supertype_of| state_of_biological_system
    state_of_ordinary_biological_object ==>|supertype_of| in_place_biological_component
    state_of_ordinary_biological_object ==>|supertype_of| ordinary_biological_object

    ordinary_biological_object ==>|supertype_of| biological_system

    class_of_state_of_ordinary_biological_object ==>|supertype_of| class_of_state_of_biological_system
    class_of_state_of_ordinary_biological_object ==>|supertype_of| class_of_in_place_biological_component
    class_of_state_of_ordinary_biological_object ==>|supertype_of| class_of_ordinary_biological_object

    class_of_ordinary_biological_object ==>|supertype_of| kind_of_ordinary_biological_object
    class_of_ordinary_biological_object ==>|supertype_of| class_of_biological_system

    state_of_ordinary_biological_object -.->|"(RT) member_of S[1:?]"| class_of_state_of_ordinary_biological_object
    state_of_ordinary_biological_object -.->|"(RT) temporal_part_of S[1:?]"| ordinary_biological_object
    ordinary_biological_object -.->|"(RT) member_of S[1:?]"| class_of_ordinary_biological_object
    ordinary_biological_object -.->|"(RT) member_of_kind S[1:?]"| kind_of_ordinary_biological_object_

    link21_1 --> state_of_ordinary_biological_object
    link21_2 --> ordinary_biological_object
    link21_3 --> class_of_ordinary_biological_object
    link21_4 --> class_of_state_of_ordinary_biological_object
```
