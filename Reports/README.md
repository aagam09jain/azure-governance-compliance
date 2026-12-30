# Azure Policy reports

Aagam Jain

[One-page case study](Azure-Policy-Case-Study.pdf) covers the blocked deployment, successful retry and correction of a missing classification tag, and two further denials.

[Seven-page project report](Azure-Policy-Project-Report.pdf) traces each finding to the Azure portal evidence and explains the limits of the six tests.

Both tag assignments passed on the same virtual network. The regional assignment evaluated zero resources.

[Evidence register](../Evidence/README.md) | [Compliance review](../Compliance/README.md) | [Policy configuration](../Policies/README.md)

## Deployment checks and final review

### TC-05 · Missing classification

I supplied Owner = ITsecurity in [UAE North](../Evidence/E19.png) and omitted only DataClassification. The [Activity Log](../Evidence/E22.png) recorded RequestDisallowedByPolicy and identified the missing key. This confirms the expected behaviour of [GOV-02](../Evidence/E18.png). The excerpt does not name the assignment.

### TC-06 · Region outside the subscription list

I supplied [both tags](../Evidence/E23.png) in Central India, which falls outside the [five permitted regions](../Evidence/E26.png). The [Activity Log](../Evidence/E25.png) recorded RequestDisallowedByAzure and identified the subscription restriction. This test covers one location under Azure for Students.

### Final review

Both requests passed the initial portal check and failed during deployment validation as expected. The [inventory](../Evidence/E27.png) shows only the original virtual network in the lab group. The [dashboard](../Evidence/E28.png) shows both tag assignments at 1/1 and the regional assignment at 0/0. The tests establish neither tag accuracy nor legal compliance with residency requirements.

