```mermaid
---
config:
    layout: elk
---
graph LR
    classDef linkNode fill:#808080

    class_of_socially_constructed_activity["class_of_socially_constructed_activity"]
    class_of_reaching_agreement(["39,2 class_of_reaching_agreement"])
    class_of_agreement_process(["39,1 class_of_agreement_process"])
    class_of_agreement_execution(["3,3 class_of_agreement_execution"])
    class_of_offer(["44,2 class_of_offer"])

    class_of_reaching_agreement_(["39,2 class_of_reaching_agreement"])
    class_of_agreement_execution_(["39,3 class_of_agreement_execution"])

    link38_1(["38,1 (16,29,37)"]):::linkNode

    class_of_socially_constructed_activity ==>|supertype_of| class_of_reaching_agreement
    class_of_socially_constructed_activity ==>|supertype_of| class_of_agreement_process
    class_of_socially_constructed_activity ==>|supertype_of| class_of_agreement_execution
    class_of_socially_constructed_activity ==>|supertype_of| class_of_offer

    class_of_socially_constructed_activity -.->|"part_of_by_class S[1:?]"| class_of_reaching_agreement_
    class_of_socially_constructed_activity -.->|"part_of_by_class_ S[1:?]"| class_of_agreement_execution_

    link38_1 --> class_of_socially_constructed_activity
```
