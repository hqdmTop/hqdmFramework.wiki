```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_organization_component["state_of_organization_component"]
    organization_component["organization_component"]

    state_of_position["state_of_position"]
    position["position"]
    person_in_position["person_in_position"]

    class_of_state_of_organization_component["class_of_state_of_organization_component"]
    class_of_organization_component["class_of_organization_component"]

    class_of_state_of_position["class_of_state_of_position"]
    class_of_person_in_position["class_of_person_in_position"]
    class_of_position["class_of_position"]

    kind_of_organization_component["kind_of_organization_component"]
    kind_of_position["kind_of_position"]

    organization(["31,1 organization"])

    link33_1(["33,1 (19)"]):::linkNode
    link33_2(["33,2 (18,29)"]):::linkNode
    link33_3(["33,3 (9,10,31)"]):::linkNode
    link33_4(["33,4 (18,29)"]):::linkNode
    link33_5(["33,5 (18,29)"]):::linkNode
    link33_6(["33,6 (18,29)"]):::linkNode
    link33_7(["33,7 (19,23)"]):::linkNode

    state_of_organization_component ==>|supertype_of| state_of_position
    state_of_organization_component ==>|supertype_of| organization_component
    organization_component ==>|supertype_of| position
    state_of_position ==>|supertype_of| position
    state_of_position ==>|supertype_of| person_in_position

    class_of_state_of_organization_component ==>|supertype_of| class_of_organization_component
    class_of_state_of_organization_component ==>|supertype_of| class_of_state_of_position
    class_of_organization_component ==>|supertype_of| kind_of_organization_component
    class_of_organization_component ==>|supertype_of| class_of_position
    kind_of_organization_component ==>|supertype_of| class_of_position
    class_of_state_of_position ==>|supertype_of| class_of_person_in_position
    class_of_state_of_position ==>|supertype_of| class_of_position
    class_of_position ==>|supertype_of| kind_of_position

    state_of_organization_component -.->|"(RT) member_of S[1:?]"| class_of_state_of_organization_component
    state_of_organization_component -.->|"(RT) temporal_part_of S[1:?]"| organization_component
    organization_component -.->|"(RT) member_of S[1:?]"| class_of_organization_component
    organization_component -.->|"(RT) member_of_kind S[1:?]"| kind_of_organization_component
    organization_component -->|"(RT) component_of S[1:1]"| organization

    state_of_position -.->|"(RT) member_of S[1:?]"| class_of_state_of_position
    state_of_position -.->|"(RT) temporal_part_of S[1:?]"| position
    position -.->|"(RT) member_of S[1:?]"| class_of_position
    position -.->|"(RT) member_of_kind S[1:?]"| kind_of_position
    person_in_position -.->|"(RT) member_of S[1:?]"| class_of_person_in_position

    link33_1 --> class_of_person_in_position
    link33_2 --> class_of_state_of_organization_component
    link33_3 --> kind_of_organization_component
    link33_4 --> class_of_organization_component
    link33_5 --> organization_component
    link33_6 --> state_of_organization_component
    link33_7 --> person_in_position
```
