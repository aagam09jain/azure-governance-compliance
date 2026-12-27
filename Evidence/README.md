# Azure Policy evidence register

Aagam Jain · One virtual network

The owner rule blocked the first deployment. The classification rule identified a missing tag after deployment. I closed FIND-01 after rechecking both controls. Each rule evaluated the same network.

| Exhibit | Stage | Observation |
|---|---|---|
| [E00](E00.png) | Setup | Filtered inventory showed no resources |
| [E01](E01.png) | Setup | Lab resource group created |
| [E02](E02.png) | Setup | GOV-01 assignment |
| [E03](E03.png) | GOV-01 denial | Untagged VNet failed |
| [E04](E04.png) | GOV-01 denial | Failed validation events |
| [E05](E05.png) | GOV-01 denial | Azure policy denial action |
| [E06](E06.png) | GOV-01 denial | GOV-01 named in JSON |
| [E07](E07.png) | GOV-01 retry | Owner tag entered |
| [E08](E08.png) | GOV-01 retry | Deployment completed |
| [E09](E09.png) | GOV-01 retry | Owner tag persisted |
| [E10](E10.png) | GOV-02 finding | GOV-02 assignment |
| [E11](E11.png) | GOV-02 finding | 0/1 overall, GOV-02 non-compliant |
| [E12](E12.png) | GOV-02 finding | VNet non-compliance detail |
| [E13](E13.png) | GOV-02 closure | Both tags persisted |
| [E14](E14.png) | GOV-02 closure | Overall 1/1 (100%) |
| [E15](E15.png) | GOV-02 closure | Both tag controls 1/1, regional policy 0/0 |
| [E16](E16.png) | Cost review | No cost reported at capture. Final billing remains unconfirmed. |

## Reading the results

![Final policy results](E15.png)

The regional policy evaluated zero resources. A separate denial test for GOV-02 remains open. The tag checks establish presence only.

The exhibits are cropped portal screenshots. E04 masks the time columns, E05 masks the event timestamp, E06 masks account identifiers and E08 masks the numeric suffix of the deployment name. The original records are retained privately.
