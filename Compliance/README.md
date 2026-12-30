# Azure Policy compliance review

Aagam Jain | One virtual network

[Control workbook](Azure-Policy-Workbook.xlsx) | [Azure compliance export](Final-Compliance-Report.csv) | [Evidence register](../Evidence/README.md)

| Control | Test and evidence | Final result |
|---|---|---|
| GOV-01 | Azure [denied the request](../Evidence/E06.png) without Owner. The [tagged retry](../Evidence/E08.png) succeeded. | 1 of 1 compliant |
| GOV-02 | Azure flagged a [missing classification](../Evidence/E12.png). I added [DataClassification = Internal](../Evidence/E13.png) and verified the [final result](../Evidence/E15.png). | 1 of 1 compliant |

Both assignments evaluated the same network. The regional policy evaluated zero resources.

## Finding closure

FIND-01 closed after the classification check changed from [0 of 1](../Evidence/E11.png) to [1 of 1](../Evidence/E15.png). The checks establish tag presence. Confirming the accuracy of each value requires further review.

The CSV preserves the portal export. The workbook adds test observations, illustrative risk ratings and potential ISO control mappings.

The [project diary](../Project-Diary.md) records the separate deployment tests for missing classification and regional restrictions.
