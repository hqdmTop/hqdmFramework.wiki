```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    transfer_of_ownership["transfer_of_ownership"]
    transfer_of_ownership_of_money["transfer_of_ownership_of_money"]

    asset(["35,1 asset"])
    beginning_of_ownership(["35,3 beginning_of_ownership"])
    ending_of_ownership(["35,4 ending_of_ownership"])
    transferee["transferee"]
    transferor["transferor"]
    owner(["35,2 owner"])
    exchange_of_goods_and_moneyA(["42,4 exchange_of_goods_and_money"])

    money_asset["money_asset"]
    exchange_of_goods_and_moneyB(["42,4 exchange_of_goods_and_money"])

    link36_1(["36,1 (34,35)"]):::linkNode
    link36_2(["36,2 (37,42)"]):::linkNode
    link36_3(["36,3 (42)"]):::linkNode
    link36_4(["36,4 (15,30)"]):::linkNode
    link36_5(["36,5 (15,30)"]):::linkNode

    transfer_of_ownership ==>|supertype_of| transfer_of_ownership_of_money

    transfer_of_ownership -->|"(RT) references S[1:1]"| asset
    transfer_of_ownership -->|"causes_begining S[1:1]"| beginning_of_ownership
    transfer_of_ownership -->|"causes_ending S[1:1]"| ending_of_ownership
    transfer_of_ownership -.->|"(RT) part_of S[1:1]"| exchange_of_goods_and_moneyA
    transferee -->|"(RT) participant_in S[1:?] (RT) (INV) consists_of_participant_ S[1:1]"| transfer_of_ownership
    transferor -->|"(RT) participant_in S[1:?] (RT) (INV) consists_of_participant S[1:1]"| transfer_of_ownership
    transferor -->|"(RT) temporal_part_of S[1:1]"| owner
    transfer_of_ownership_of_money -->|"(RT) part_of S[1:1]"| exchange_of_goods_and_moneyB
    transfer_of_ownership_of_money -->|"(RT) references S[1:1]"| money_asset

    link36_1 --> money_asset
    link36_2 --> transfer_of_ownership
    link36_3 --> transfer_of_ownership_of_money
    link36_4 --> transferee
    link36_5 --> transferor
```
