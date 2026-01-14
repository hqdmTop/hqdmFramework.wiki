```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_socially_constructed_object["state_of_socially_constructed_object"]
    state_of_socially_constructed_activity["state_of_socially_constructed_activity"]
    state_of_organization(["31,2 state_of_organization"])
    state_of_organization_component(["33,6 state_of_organization_component"])
    state_of_amount_of_money(["34,2 state_of_amount_of_money"])
    state_of_sign(["45,6 state_of_sign"])

    socially_constructed_object["socially_constructed_object"]
    socially_constructed_activity(["37,1 socially_constructed_activity"])
    organization(["31,1 organization"])
    organisation_component(["33,5 organisation_component"])
    amount_of_money(["34,1 amount_of_money"])
    sign(["45,5 sign"])

    class_of_state_of_socially_constructed_object["class_of_state_of_socially_constructed_object"]
    class_of_state_of_socially_constructed_activity(["16,3 class_of_state_of_socially_constructed_activity"])
    class_of_state_of_organization(["31,4 class_of_state_of_organization"])
    class_of_state_of_organization_component(["33,2 class_of_state_of_organization_component"])
    class_of_state_of_amount_of_money(["34,4 class_of_state_of_amount_of_money"])
    class_of_state_of_sign(["45,2 class_of_state_of_sign"])

    class_of_socially_constructed_object["class_of_socially_constructed_object"]
    kind_of_socially_constructed_object(["9,5 kind_of_socially_constructed_object"])
    class_of_socially_constructed_activity(["38,1 class_of_socially_constructed_activity"])
    class_of_organization(["31,3 class_of_organization"])
    class_of_organization_component(["33,4 class_of_organization_component"])
    class_of_amount_of_money(["34,3 class_of_amount_of_money"])
    class_of_sign(["45,1 class_of_sign"])

    kind_of_socially_constructed_object_(["9,5 kind_of_socially_constructed_object"])

    link29_1(["29,1 (25)"]):::linkNode
    link29_2(["29,2 (25)"]):::linkNode
    link29_3(["29,3 (14)"]):::linkNode
    link29_4(["29,4 (25)"]):::linkNode
    link29_5(["29,5 (25)"]):::linkNode

    state_of_socially_constructed_object ==>|supertype_of| state_of_socially_constructed_activity
    state_of_socially_constructed_object ==>|supertype_of| state_of_organization
    state_of_socially_constructed_object ==>|supertype_of| state_of_organization_component
    state_of_socially_constructed_object ==>|supertype_of| state_of_amount_of_money
    state_of_socially_constructed_object ==>|supertype_of| state_of_sign
    state_of_socially_constructed_object ==>|supertype_of| socially_constructed_object

    socially_constructed_object ==>|supertype_of| socially_constructed_activity
    socially_constructed_object ==>|supertype_of| organization
    socially_constructed_object ==>|supertype_of| organisation_component
    socially_constructed_object ==>|supertype_of| amount_of_money
    socially_constructed_object ==>|supertype_of| sign

    class_of_state_of_socially_constructed_object ==>|supertype_of| class_of_state_of_socially_constructed_activity
    class_of_state_of_socially_constructed_object ==>|supertype_of| class_of_state_of_organization
    class_of_state_of_socially_constructed_object ==>|supertype_of| class_of_state_of_organization_component
    class_of_state_of_socially_constructed_object ==>|supertype_of| class_of_state_of_amount_of_money
    class_of_state_of_socially_constructed_object ==>|supertype_of| class_of_state_of_sign
    class_of_state_of_socially_constructed_object ==>|supertype_of| class_of_socially_constructed_object

    class_of_socially_constructed_object ==>|supertype_of| kind_of_socially_constructed_object
    class_of_socially_constructed_object ==>|supertype_of| class_of_socially_constructed_activity
    class_of_socially_constructed_object ==>|supertype_of| class_of_organization
    class_of_socially_constructed_object ==>|supertype_of| class_of_organization_component
    class_of_socially_constructed_object ==>|supertype_of| class_of_amount_of_money
    class_of_socially_constructed_object ==>|supertype_of| class_of_sign

    state_of_socially_constructed_object -.->|"(RT) member_of S[1:?]"| class_of_state_of_socially_constructed_object
    state_of_socially_constructed_object -.->|"(RT) temporal_part_of S[1:?]"| socially_constructed_object
    socially_constructed_object -.->|"(RT) member_of S[1:?]"| class_of_socially_constructed_object
    socially_constructed_object -.->|"(RT) member_of_kind S[1:?]"| kind_of_socially_constructed_object_

    link29_1 --> state_of_socially_constructed_object
    link29_2 --> socially_constructed_object
    link29_3 --> state_of_socially_constructed_activity
    link29_4 --> class_of_state_of_socially_constructed_object
    link29_5 --> class_of_socially_constructed_object
```
