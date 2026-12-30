# Azure Policy compliance review

Aagam Jain | One virtual network

[Control workbook](Azure-Policy-Workbook.xlsx) | [Azure compliance export](Final-Compliance-Report.csv) | [Evidence register](../Evidence/README.md)

| Control | Test and evidence | Final result |
|---|---|---|
| GOV-01 | Azure [denied the request](../Evidence/E06.png) without Owner. The [tagged retry](../Evidence/E08.png) succeeded. | 1 of 1 compliant |
| GOV-02 | Azure flagged a [missing classification](../Evidence/E12.png). I added [DataClassification = Internal](../Evidence/E13.png) and verified the [final result](../Evidence/E15.png). | 1 of 1 compliant |

Both assignments evaluated the same network. The regional policy evaluated zero resources.

## Finding closure

FIND-01 closed after the classification check changed from [0 of 1](../Evidence/E11.png) to [1 of 1](../Evidence/E14.png).  The checks establish tag presence. Confirming the accuracy of each value requires further review.

The CSV preserves the portal export. The workbook adds test observations, illustrative risk ratings and potential ISO control mappings.

## Deployment checks and final review

### TC-05 · Missing classification

I supplied Owner = ITsecurity in [UAE North](../Evidence/E19.png) and omitted only DataClassification. The [Activity Log](../Evidence/E22.png) recorded RequestDisallowedByPolicy and identified the missing key. This confirms the expected behaviour of [GOV-02](../Evidence/E18.png). The excerpt does not name the assignment.

### TC-06 · Region outside the subscription list

I supplied [both tags](../Evidence/E23.png) in Central India, which falls outside the [five permitted regions](../Evidence/E26.png). The [Activity Log](../Evidence/E25.png) recorded RequestDisallowedByAzure and identified the subscription restriction. This test covers one location under Azure for Students.

### Final review

Both requests passed the initial portal check and failed during deployment validation as expected. The [inventory](../Evidence/E27.png) shows only the original virtual network in the lab group. The [dashboard](../Evidence/E28.png) shows both tag assignments at 1/1 and the regional assignment at 0/0. The tests establish neither tag accuracy nor legal compliance with residency requirements.

