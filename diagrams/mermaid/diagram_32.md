```mermaid
---
config:
   layout: elk
---
graph RL
   classDef linkNode fill:#808080

   employment["employment"]
   employer["employer"]
   employee["employee"]

   link32_1(["32,1 (13)"]):::linkNode
   link32_2(["32,2 (15,30)"]):::linkNode
   link32_3(["32,3 (15,23)"]):::linkNode

   %% employment <---|"(RT) participant_in S[1:1] (RT) (INV) consists_of_participant_ S[1:1])"| employer
   %% employment <---|"(RT) participant_in S[1:1] (INV) consists_of_participant_ S[1:1])"| employee

   employer -->|"(RT) participant_in S[1:1] (RT) (INV) consists_of_participant_ S[1:1])"| employment
   employee -->|"(RT) participant_in S[1:1] (INV) consists_of_participant_ S[1:1])"| employment

   %% employment -->|"(RT) (INV) consists_of_participant_ S[1:1])"| employer
   %% employment -->|"(INV) consists_of_participant_ S[1:1])"| employee
   %% employer -->|"(RT) participant_in S[1:1]"| employment
   %% employee -->|"(RT) participant_in S[1:1]"| employment

   link32_1 --> employment
   link32_2 --> employer
   link32_3 --> employee
```
