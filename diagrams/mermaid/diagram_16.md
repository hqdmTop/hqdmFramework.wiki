```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    class_of_participant["class_of_participant"]
    role["role"]

    class_of_state_of_association["class_of_state_of_association"]
    class_of_association["class_of_association"]
    kind_of_association["kind_of_association"]
    class_of_representation(["45,7 class_of_representation"])

    class_of_state_of_activity["class_of_state_of_activity"]
    class_of_state_of_socially_constructed_activity["class_of_state_of_socially_constructed_activity"]
    class_of_activity["class_of_activity"]
    kind_of_activity["kind_of_activity"]
    class_of_socially_constructed_activity(["38,1 class_of_socially_constructed_activity"])

    class_of_event(["5,1 class_of_event"])
    classA(["2,1 class"])
    classB(["2,1 class"])

    link16_1(["16,1 (6,14)"]):::linkNode
    link16_2(["16,2 (6,14)"]):::linkNode
    link16_3(["16,3 (29)"]):::linkNode
    link16_4(["16,4 (9,14)"]):::linkNode
    link16_5(["16,5 (9,10,15,22,26)"]):::linkNode
    link16_6(["16,6 (7,15)"]):::linkNode
    link16_7(["16,7 (9,13)"]):::linkNode
    link16_8(["16,8 (6,13)"]):::linkNode
    link16_9(["16,9 (6,13)"]):::linkNode

    class_of_participant ==>|supertype_of| role
    class_of_state_of_association ==>|supertype_of| class_of_association
    class_of_association ==>|supertype_of| kind_of_association
    class_of_association ==>|supertype_of| class_of_representation
    class_of_state_of_activity ==>|supertype_of| class_of_activity
    class_of_state_of_socially_constructed_activity ==>|supertype_of| class_of_activity
    class_of_activity ==>|supertype_of| kind_of_activity
    class_of_activity ==>|supertype_of| class_of_socially_constructed_activity

    role -.->|"part_of_by_class_ S[1:?] (INV) consists_of_by_class S[2:?]"| kind_of_association
    role -.->|"part_of_by_class S[1:?] (INV) consists_of_by_class S[1:?]"| kind_of_activity
    kind_of_activity -.->|"causes_by_class S[1:?]"| class_of_event
    kind_of_activity -.->|"references_by_class S[1:?]"| classA
    kind_of_activity -.->|"determines_by_class S[1:?]"| classB

    link16_1 --> class_of_activity
    link16_2 --> class_of_state_of_activity
    link16_3 --> class_of_state_of_socially_constructed_activity
    link16_4 --> kind_of_activity
    link16_5 --> role
    link16_6 --> class_of_participant
    link16_7 --> kind_of_association
    link16_8 --> class_of_association
    link16_9 --> class_of_state_of_association
```
