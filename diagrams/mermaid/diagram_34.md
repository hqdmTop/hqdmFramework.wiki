```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    state_of_amount_of_money["state_of_amount_of_money"]
    amount_of_money["amount_of_money"]
    money_asset(["36,1 money_asset"])

    class_of_state_of_amount_of_money["class_of_state_of_amount_of_money"]
    class_of_amount_of_money["class_of_amount_of_money"]
    currency["currency"]
    price(["44,1 price"])

    link34_1(["34,1 (7,29)"]):::linkNode
    link34_2(["34,2 (7,29)"]):::linkNode
    link34_3(["34,3 (7,29)"]):::linkNode
    link34_4(["34,4 (7,29)"]):::linkNode

    state_of_amount_of_money ==>|supertype_of| amount_of_money
    state_of_amount_of_money ==>|supertype_of| money_asset

    class_of_state_of_amount_of_money ==>|supertype_of| class_of_amount_of_money
    class_of_amount_of_money ==>|supertype_of| currency
    class_of_amount_of_money ==>|supertype_of| price

    state_of_amount_of_money -.->|"(RT) member_of S[1:?]"| class_of_state_of_amount_of_money
    state_of_amount_of_money -.->|"(RT) temporal_part-of S[1:1]"| amount_of_money
    amount_of_money -.->|"(RT) member_of S[1:?]"| class_of_amount_of_money
    amount_of_money -.->|"member_of_currency S[1:?]"| currency

    link34_1 --> amount_of_money
    link34_2 --> state_of_amount_of_money
    link34_3 --> class_of_amount_of_money
    link34_4 --> class_of_state_of_amount_of_money
```
