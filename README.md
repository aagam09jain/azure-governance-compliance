# Microsoft Azure Cloud Governance and Compliance

**Aagam Jain** · Independent Azure for Students lab

`Azure Policy` `Control testing` `1 virtual network` `1 finding closed`

**[Open the interactive case study](https://aagam09jain.github.io/azure-governance-compliance/)**

Azure blocked a new virtual network when I omitted the owner tag. When I introduced a classification rule after deployment, Azure flagged the existing network for review. I added the missing classification tag and verified that both checks passed on the same network.

All six tests produced the expected results. The [project diary](Project-Diary.md) records the steps and evidence.

**[One-page case study (PDF)](Reports/Azure-Policy-Case-Study.pdf)** · [Technical report (PDF)](Reports/Azure-Policy-Project-Report.pdf) · [Control workbook (Excel)](Compliance/Azure-Policy-Workbook.xlsx)

## Results at a glance

| Control | Before correction | After correction |
|---|---|---|
| GOV-01 · Ownership | Azure [denied the deployment](Evidence/E06.png) because `Owner` was missing. | The [retry succeeded](Evidence/E08.png). I verified [`Owner=ITsecurity`](Evidence/E09.png) on the deployed network. |
| GOV-02 · Classification | The existing network [failed the classification check](Evidence/E12.png). | I added [`DataClassification=Internal`](Evidence/E13.png) and retained the owner. Azure reported 1 of 1 compliant. |

### How I verified closure

Before the correction, the owner check passed while the classification check failed. That isolated the missing field on `vnet-grc-lab`.

![Azure Policy before correction. GOV-02 shows 0 of 1 compliant and GOV-01 shows 1 of 1.](Evidence/E11.png)

I kept **FIND-01** open until the dashboard reflected the change. I then compared each policy row with the [Azure compliance export (CSV)](Compliance/Final-Compliance-Report.csv) before closing the finding.

![Final Azure Policy results. Both tag assignments show 1 of 1 compliant. The regional assignment shows 0 of 0.](Evidence/E15.png)

**Scope of the result.** The two tag checks covered one network in `rg-privacy-grc-lab`. The export shows 0/0 for location. TC-06 tested enforcement separately.

## Two further deployment tests

Both requests passed the initial portal check. Azure then rejected each during deployment validation.

| Test | Request | Activity Log evidence |
|---|---|---|
| TC-05 | [UAE North with only the owner tag](Evidence/E19.png) | [RequestDisallowedByPolicy](Evidence/E22.png) identified the missing DataClassification tag. |
| TC-06 | [Central India with both tags](Evidence/E23.png) | [RequestDisallowedByAzure](Evidence/E25.png) identified the subscription restriction. Central India was outside the [five allowed regions](Evidence/E26.png). |

The [final inventory](Evidence/E27.png) showed only the original network in the lab group. The [final dashboard](Evidence/E28.png) showed 1/1 for each tag check and 0/0 for location.

## How I investigated the deployment failure

The [failed deployment](Evidence/E03.png) showed that Azure rejected the request. To identify the cause, I followed the [Activity Log](Evidence/E04.png) to the [denial event](Evidence/E05.png) and checked the assignment name in its JSON record.

![Activity Log JSON showing the deny effect and GOV-01-Mandatory-Owner-Tag. The dark band masks identifiers.](Evidence/E06.png)

## Review the project

| Resource | What to look for |
|---|---|
| [Project diary](Project-Diary.md) | Decisions, troubleshooting and verification steps |
| [Policy documentation](Policies/README.md) · [Assignment parameters](Policies/assignment-parameters.json) | Scope, required keys and reconstructed settings for both assignments |
| [Evidence register](Evidence/README.md) | 29 cropped Azure portal exhibits, E00 through E28 |
| [Compliance review](Compliance/README.md) | Test results, risk register and finding closure |
| [Reports](Reports/README.md) | Summary and detailed assessment |
| [References](References/README.md) | Microsoft guidance and illustrative ISO/IEC 27001 control mapping |

## Scope and limitations

The tag rules checked whether each key was present. Verifying the owner and classification values would require separate review. The regional test covered one denied location. These results cannot establish legal data residency compliance or ISO certification.

## Offline access

Download and extract the repository, then open `index.html` in a browser. The dashboard compares two recorded evaluations. The [evidence register](Evidence/README.md) explains how the screenshots were redacted.

**Aagam Jain** · Lawyer pursuing the Master of Cyber Law and Information Security (MCLIS) at National Law Institute University, Bhopal · [LinkedIn](https://www.linkedin.com/in/aagam-jain-95a591184/)
