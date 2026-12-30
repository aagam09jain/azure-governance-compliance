# Project diary | Azure Policy tag controls

**Aagam Jain** · Azure for Students

I tested two questions on one virtual network. Could I deploy it without an owner? What would happen if a classification rule took effect after deployment?

Azure blocked the unowned deployment. It later flagged the existing network for missing classification. I closed **FIND-01** after the compliance results reflected the correction.

## 1. Establishing the scope

My initial inventory listed seven legacy resources. After cleanup, the [filtered inventory](Evidence/E00.png) showed no matches. I created [rg-privacy-grc-lab](Evidence/E01.png) in Central India to keep the two assignments together. The virtual network, `vnet-grc-lab`, was in UAE North.

## 2. Assigning the ownership control

I [assigned the ownership rule](Evidence/E02.png) using the built-in policy *Require a tag on resources*. The rule required an owner on resources in the lab group.

## 3. Tracing the failed deployment and retrying

| Test | What I did | What I verified |
|---|---|---|
| TC-01 | Submitted a deployment without `Owner`. | The [deployment failed](Evidence/E03.png). I followed the [validation events](Evidence/E04.png) to the [policy denial](Evidence/E05.png). The [event JSON](Evidence/E06.png) named `GOV-01-Mandatory-Owner-Tag`. |
| TC-02 | Added [Owner = ITsecurity](Evidence/E07.png) and retried. | Azure [completed the deployment](Evidence/E08.png). I opened the deployed resource and [verified the saved tag](Evidence/E09.png). |

The failure banner alone left the cause unclear. The assignment name in the event record connected the refusal to the rule I was testing.

## 4. Assessing the existing network

I introduced the [DataClassification requirement](Evidence/E10.png) after the network was already running. This sequence gave me an existing resource to evaluate.

The [dashboard](Evidence/E11.png) showed 0 of 1 compliant for GOV-02 and 1 of 1 for GOV-01. I recorded FIND-01 against classification.

## 5. Identifying the missing field

The [finding details](Evidence/E12.png) identified the missing field as tags[DataClassification]. I had created the network before introducing GOV-02. The ownership requirement had already been met.

## 6. Correcting the resource

I added DataClassification = Internal manually and [verified both tags](Evidence/E13.png). Owner remained ITsecurity. I kept the finding open until Azure evaluated the network again.

## 7. Verifying closure

The [overall result](Evidence/E14.png) changed to 1 of 1 compliant. I checked the [assignment rows](Evidence/E15.png) against the [CSV export](Compliance/Final-Compliance-Report.csv). Both tag rules passed on the same network, so I closed FIND-01.

[Cost Analysis](Evidence/E16.png) reported no cost for the selected period. The final billed amount remained unconfirmed.


## Deployment checks and final review

## 8. TC-05 · Missing classification

I supplied Owner = ITsecurity in [UAE North](Evidence/E19.png) and omitted only DataClassification. The [Activity Log](Evidence/E22.png) recorded RequestDisallowedByPolicy and identified the missing key. This confirms the expected behaviour of [GOV-02](Evidence/E18.png). The excerpt does not name the assignment.

## 9. TC-06 · Region outside the subscription list

I supplied [both tags](Evidence/E23.png) in Central India, which falls outside the [five permitted regions](Evidence/E26.png). The [Activity Log](Evidence/E25.png) recorded RequestDisallowedByAzure and identified the subscription restriction. This test covers one location under Azure for Students.

## 10. Final review

Both requests passed the initial portal check and failed during deployment validation as expected. The [inventory](Evidence/E27.png) shows only the original virtual network in the lab group. The [dashboard](Evidence/E28.png) shows both tag assignments at 1/1 and the regional assignment at 0/0. The tests establish neither tag accuracy nor legal compliance with residency requirements.

[Evidence register](Evidence/README.md) · [Technical report](Reports/Azure-Policy-Project-Report.pdf)