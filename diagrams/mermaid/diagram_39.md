```mermaid
---
config:
    layout: elk
---
graph TD
    classDef linkNode fill:#808080

    reaching_agreement["reaching_agreement"]
    agree_contract(["40,5 agree_contract"])

    agreement_process["agreement_process"]
    contract_process(["40,4 contract_process"])

    agreement_execution["agreement_execution"]
    contract_execution(["40,6 contract_execution"])

    class_of_reaching_agreement["class_of_reaching_agreement"]
    class_of_agree_contract(["40,2 class_of_agree_contract"])

    class_of_agreement_process["class_of_agreement_process"]
    class_of_contract_process(["40,1 class_of_contract_process"])

    class_of_agreement_execution["class_of_agreement_execution"]
    class_of_contract_execution(["40,3 class_of_contract_execution"])

    link39_1(["39,1 (37)"]):::linkNode
    link39_2(["39,2 (37)"]):::linkNode
    link39_3(["39,3 (37)"]):::linkNode
    link39_4(["39,4 (38)"]):::linkNode
    link39_5(["39,5 (38)"]):::linkNode
    link39_6(["39,6 (38)"]):::linkNode

    reaching_agreement ==>|supertype_of| agree_contract
    agreement_process ==>|supertype_of| contract_process
    agreement_execution ==>|supertype_of| contract_execution
    class_of_reaching_agreement ==>|supertype_of| class_of_agree_contract
    class_of_agreement_process ==>|supertype_of| class_of_contract_process
    class_of_agreement_execution ==>|supertype_of| class_of_contract_execution

    reaching_agreement -.->|"(RT) member_of S[1:?]"| class_of_reaching_agreement
    reaching_agreement -->|"(RT) part_of S[1:1] (RT) (INV) consists_of S[1:1]"| agreement_process
    agreement_process -.->|"(RT) member_of S[1:?]"| class_of_agreement_process
    agreement_execution -.->|"(RT) member_of S[1:?]"| class_of_agreement_execution
    agreement_execution -.->|"(RT) part_of S[1:1] (INV) consists_of_ S[1:?]"| agreement_process
    class_of_reaching_agreement -.->|"(RT) part_of_by_class S[1:?]"| class_of_agreement_process
    class_of_agreement_execution -.->|"(RT) part_of_by_class S[1:?]"| class_of_agreement_process

    link39_1 --> class_of_agreement_process
    link39_2 --> class_of_reaching_agreement
    link39_3 --> class_of_agreement_execution
    link39_4 --> agreement_process
    link39_5 --> reaching_agreement
    link39_6 --> agreement_execution
```
