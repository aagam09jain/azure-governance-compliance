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
| [E17](E17.png) | Missing tag warning | The portal identified the missing DataClassification key. |
| [E18](E18.png) | Classification parameter | GOV-02 requires DataClassification. |
| [E19](E19.png) | UAE North with Owner only | The UAE North request included Owner only. |
| [E20](E20.png) | TC-05 deployment failed | Azure rejected the UAE North deployment. |
| [E21](E21.png) | Policy violation summary | The summary identified a policy violation without naming the rule. |
| [E22](E22.png) | TC-05 classification denial | RequestDisallowedByPolicy identified the missing classification tag. |
| [E23](E23.png) | Central India with both tags | The Central India request included both required tags. |
| [E24](E24.png) | TC-06 deployment failed | Azure rejected the Central India deployment. |
| [E25](E25.png) | TC-06 regional denial | RequestDisallowedByAzure identified the subscription region restriction. |
| [E26](E26.png) | Five permitted regions | The allowed list includes UAE North and excludes Central India. |
| [E27](E27.png) | Final resource inventory | Only the original virtual network remained in the lab group. |
| [E28](E28.png) | Final compliance review | Both tag checks passed on one network. The regional row showed 0/0. |

## Reading the results

![Final policy results](E15.png)

The regional policy evaluated zero resources.  The tag checks establish presence only.

The exhibits are cropped portal screenshots. E04 masks the time columns, E05 masks the event timestamp, E06 masks account identifiers and E08 masks the numeric suffix of the deployment name. The original records are retained privately.

## Deployment checks and final review

### TC-05 · Missing classification

I supplied Owner = ITsecurity in [UAE North](E19.png) and omitted only DataClassification. The [Activity Log](E22.png) recorded RequestDisallowedByPolicy and identified the missing key. This confirms the expected behaviour of [GOV-02](E18.png). The excerpt does not name the assignment.

### TC-06 · Region outside the subscription list

I supplied [both tags](E23.png) in Central India, which falls outside the [five permitted regions](E26.png). The [Activity Log](E25.png) recorded RequestDisallowedByAzure and identified the subscription restriction. This test covers one location under Azure for Students.

### Final review

Both requests passed the initial portal check and failed during deployment validation as expected. The [inventory](E27.png) shows only the original virtual network in the lab group. The [dashboard](E28.png) shows both tag assignments at 1/1 and the regional assignment at 0/0. The tests establish neither tag accuracy nor legal compliance with residency requirements.

