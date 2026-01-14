```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_sign["state_of_sign"]
    sign["sign"]
    class_of_state_of_sign["class_of_state_of_sign"]
    class_of_sign["class_of_sign"]
    pattern["pattern"]

    representation_by_sign["representation_by_sign"]
    recognizing_language_community["recognizing_language_community"]
    class_of_representation["class_of_representation"]
    representation_by_pattern["representation_by_pattern"]
    description["description"]
    definition["definition"]
    identification["identification"]
    identification_of_physical_quantity(["12,5 identification_of_physical_quantity"])

    thingA(["1,1 thing"])
    thingB(["1,1 thing"])
    class_(["2,1 class"])

    link45_1(["45,1 (29)"]):::linkNode
    link45_2(["45,2 (29)"]):::linkNode
    link45_3(["45,3 (13)"]):::linkNode
    link45_4(["45,4 (15,31)"]):::linkNode
    link45_5(["45,5 (15,29)"]):::linkNode
    link45_6(["45,6 (29)"]):::linkNode
    link45_7(["45,7 (16)"]):::linkNode

    state_of_sign ==>|supertype_of| sign

    class_of_state_of_sign ==>|supertype_of| class_of_sign
    class_of_sign ==>|supertype_of| pattern

    class_of_representation ==>|supertype_of| representation_by_pattern
    representation_by_pattern ==>|supertype_of| description
    representation_by_pattern ==>|supertype_of| definition
    representation_by_pattern ==>|supertype_of| identification
    identification ==>|supertype_of| identification_of_physical_quantity

    state_of_sign -.->|"(RT) member_of S[1:?]"| class_of_state_of_sign
    state_of_sign -.->|"(RT) temporal_part_of S[1:?]"| sign
    sign -.->|"(RT) member_of S[1:?]"| class_of_sign
    sign -->|"member_of_ S[1:1]"| pattern
    sign -->|"(RT) participant_in S[1:?] (INV consists_of S[1:?])"| representation_by_sign
    representation_by_sign -.->|"(RT) member_of S[1:?]"| class_of_representation
    representation_by_sign -->|"represents S[1:?]"| thingA
    representation_by_sign -->|"member_of_ S[1:1]"| representation_by_pattern
    representation_by_pattern -->|"represented S[1:?]"| thingB
    representation_by_pattern -->|"consists_of_by_class S[1:1]"| pattern
    representation_by_pattern -->|"consists_of_in_members S[1:?]"| recognizing_language_community
    definition -->|"(RT) represented S[1:1]"| class_
    recognizing_language_community -->|"(RT) participant_in S[1:?] (INV) consists_of_ S[1:?]"| representation_by_sign

    link45_1 --> class_of_sign
    link45_2 --> class_of_state_of_sign
    link45_3 --> representation_by_sign
    link45_4 --> recognizing_language_community
    link45_5 --> sign
    link45_6 --> state_of_sign
    link45_7 --> class_of_representation
```
