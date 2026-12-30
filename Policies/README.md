# Azure Policy assignments

I assigned *Require a tag on resources* twice to rg-privacy-grc-lab. Each assignment used the Deny effect with default enforcement. Each checked for the presence of one key.

| Assignment | Required key | Observed behaviour |
|---|---|---|
| [GOV-01-Mandatory-Owner-Tag](../Evidence/E02.png) | Owner | [Azure denied the request](../Evidence/E06.png) when I omitted the key. |
| [GOV-02-Mandatory-Classification](../Evidence/E10.png) | DataClassification | [Azure flagged the existing network](../Evidence/E12.png) after I introduced the rule. |

The [reconstructed parameters](assignment-parameters.json) document the scope and settings with a subscription placeholder. They are for review only. Neither assignment verified the accuracy of the value.

Azure for Students also restricted deployment to [five regions](../Evidence/E26.png). The [Central India test](../Evidence/E25.png) checked this subscription restriction separately.
