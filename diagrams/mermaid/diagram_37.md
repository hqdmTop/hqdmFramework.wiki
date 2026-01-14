```mermaid
---
config:
    layout: elk
---
graph LR
    classDef linkNode fill:#808080

    socially_constructed_activity["socially_constructed_activity"]
    reaching_agreement(["39,5 reaching_agreement"])
    agreement_process(["39,4 agreement_process"])
    agreement_execution(["39,6 agreement_execution"])
    transfer_of_ownership(["36,2 transfer_of_ownership"])
    offer(["41,1 offer"])
    acceptance_of_offer(["41,2 acceptance_of_offer"])

    class_of_socially_constructed_activity(["38,1 class_of_socially_constructed_activity"])
    reaching_agreement_(["39,5 reaching_agreement"])
    agreement_execution_(["39,6 agreement_execution"])

    link37_1(["37,1 (14,29)"]):::linkNode

    socially_constructed_activity ==>|supertype_of| reaching_agreement
    socially_constructed_activity ==>|supertype_of| agreement_process
    socially_constructed_activity ==>|supertype_of| agreement_execution
    socially_constructed_activity ==>|supertype_of| transfer_of_ownership
    socially_constructed_activity ==>|supertype_of| offer
    socially_constructed_activity ==>|supertype_of| acceptance_of_offer

    socially_constructed_activity -.->|"(RT) member_of S[1:?]"| class_of_socially_constructed_activity
    socially_constructed_activity -.->|"(RT) part_of S[1:?]"| reaching_agreement_
    socially_constructed_activity -.->|"part_of_ S[1:?]"| agreement_execution_

    link37_1 --> socially_constructed_activity
```
