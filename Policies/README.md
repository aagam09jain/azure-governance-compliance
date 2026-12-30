# Azure Policy assignments

I assigned *Require a tag on resources* twice to rg-privacy-grc-lab. Each assignment used the Deny effect with default enforcement. Each checked for the presence of one key.

| Assignment | Required key | Observed behaviour |
|---|---|---|
| [GOV-01-Mandatory-Owner-Tag](../Evidence/E02.png) | Owner | [Azure denied the request](../Evidence/E06.png) when I omitted the key. |
| [GOV-02-Mandatory-Classification](../Evidence/E10.png) | DataClassification | [Azure flagged the existing network](../Evidence/E12.png) after I introduced the rule. |

The [reconstructed parameters](assignment-parameters.json) document the scope and settings with a subscription placeholder. They are for review only. Neither assignment verified the accuracy of the value. 

## Deployment checks and final review

### TC-05 · Missing classification

I supplied Owner = ITsecurity in [UAE North](../Evidence/E19.png) and omitted only DataClassification. The [Activity Log](../Evidence/E22.png) recorded RequestDisallowedByPolicy and identified the missing key. This confirms the expected behaviour of [GOV-02](../Evidence/E18.png). The excerpt does not name the assignment.

### TC-06 · Region outside the subscription list

I supplied [both tags](../Evidence/E23.png) in Central India, which falls outside the [five permitted regions](../Evidence/E26.png). The [Activity Log](../Evidence/E25.png) recorded RequestDisallowedByAzure and identified the subscription restriction. This test covers one location under Azure for Students.

### Final review

Both requests passed the initial portal check and failed during deployment validation as expected. The [inventory](../Evidence/E27.png) shows only the original virtual network in the lab group. The [dashboard](../Evidence/E28.png) shows both tag assignments at 1/1 and the regional assignment at 0/0. The tests establish neither tag accuracy nor legal compliance with residency requirements.

