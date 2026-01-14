```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    offer["offer"]
    offer_for_goods(["42,3 offer_for_goods"])

    acceptance_of_offer["acceptance_of_offer"]
    acceptance_of_offer_for_goods(["42,5 acceptance_of_offer_for_goods"])

    class_of_offer(["44,2 class_of_offer"])
    agree_contract(["40,5 agree_contract"])
    agree_contract_(["40,5 agree_contract"])

    link41_1(["41,1 (37,40)"]):::linkNode
    link41_2(["41,2 (37,40)"]):::linkNode

    offer ==>|supertype_of| offer_for_goods
    acceptance_of_offer ==>|supertype_of| acceptance_of_offer_for_goods

    offer -.->|"(RT) member_of S[1:?]"| class_of_offer
    offer -.->|"(RT) part_of S[1:1]"| agree_contract
    acceptance_of_offer -->|"(RT) references S[1:1]"| offer
    acceptance_of_offer -->|"(RT) part_of S[1:1]"| agree_contract_

    link41_1 --> offer
    link41_2 --> acceptance_of_offer
```
