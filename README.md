# Microsoft Azure Cloud Governance and Compliance

**Aagam Jain** · Independent Azure for Students lab

`Azure Policy` `Control testing` `1 virtual network` `1 finding closed`

All six lab tests passed. I tested how Azure handles two missing tags at different stages of a virtual network’s life. Azure blocked deployment when I omitted the owner. When I introduced a classification rule after deployment, Azure flagged the existing network for review. I added the missing tag and verified that both rules passed on the same network.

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


## Deployment checks and final review

### TC-05 · Missing classification

I supplied Owner = ITsecurity in [UAE North](Evidence/E19.png) and omitted only DataClassification. The [Activity Log](Evidence/E22.png) recorded RequestDisallowedByPolicy and identified the missing key. This confirms the expected behaviour of [GOV-02](Evidence/E18.png). The excerpt does not name the assignment.

### TC-06 · Region outside the subscription list

I supplied [both tags](Evidence/E23.png) in Central India, which falls outside the [five permitted regions](Evidence/E26.png). The [Activity Log](Evidence/E25.png) recorded RequestDisallowedByAzure and identified the subscription restriction. This test covers one location under Azure for Students.

### Final review

Both requests passed the initial portal check and failed during deployment validation as expected. The [inventory](Evidence/E27.png) shows only the original virtual network in the lab group. The [dashboard](Evidence/E28.png) shows both tag assignments at 1/1 and the regional assignment at 0/0. The tests establish neither tag accuracy nor legal compliance with residency requirements.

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

## What remains untested

- **Accuracy of tag values.** The policies checked for the required keys. A reviewer would still need to verify the responsible team and the classification against approved criteria.

The ISO mapping illustrates how the lab evidence relates to selected controls. It does not establish certification or organisation-wide compliance.

## Open the interactive case study

Extract the complete project folder and open `index.html` in a browser. The dashboard compares two recorded Azure Policy evaluations. All exhibits and downloads are included locally.

The [evidence register](Evidence/README.md) describes the redactions applied to the public exhibits.

**Aagam Jain** · Lawyer pursuing the Master of Cyber Law and Information Security (MCLIS) at National Law Institute University, Bhopal · [LinkedIn](https://www.linkedin.com/in/aagam-jain-95a591184/)
