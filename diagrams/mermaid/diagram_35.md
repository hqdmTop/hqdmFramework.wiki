```mermaid
---
config:
    layout: elk
---
graph LR
    classDef linkNode fill:#808080

    ownership["ownership"]
    asset["asset"]
    money_asset(["36,1 money_asset"])
    owner["owner"]
    beginning_of_ownership["beginning_of_ownership"]
    ending_of_ownership["ending_of_ownership"]

    link35_1(["35,1 (15,36)"]):::linkNode
    link35_2(["35,2 (15,30,36)"]):::linkNode
    link35_3(["35,3 (5,36)"]):::linkNode
    link35_4(["35,4 (5,36)"]):::linkNode
    link35_5(["35,5 (13)"]):::linkNode

    asset ==>|supertype_of| money_asset

    asset -->|"(RT) participant_in S[1:1] (INV) consists_of_participant_ S[1:1]"| ownership
    owner -->|"(RT) participant_in S[1:1] (INV) consists_of_participant S[1:1]"| ownership
    ownership -->|"(RT) beginning"| beginning_of_ownership
    ownership -.->|"(RT) ending"| ending_of_ownership

    link35_1 --> asset
    link35_2 --> owner
    link35_3 --> beginning_of_ownership
    link35_4 --> ending_of_ownership
    link35_5 --> ownership
```
