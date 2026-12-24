# Riverside Health | Day 2 IT interview

[Project overview](./README.md) · [Day 1 asset inventory](./assets.md) · [Open Day 2 in Google Sheets](https://docs.google.com/spreadsheets/d/1saEhxNBrX5C-0qobkAJlJcTSy-nErHbEY_4Q7uFTmQY/edit?gid=418727793#gid=418727793)

## What I learned

**One EHR outage could affect three services.** Physicians could lose access to medication histories while the patient portal and billing service lose access to current records. I would ask IT to demonstrate how quickly it can restore the EHR and confirm that both services receive updates again.

## How I gathered the findings

I asked Marcus, the IT manager in an AI simulation, six initial questions and three follow-ups based on my Day 1 inventory. I mapped each answer to the assets it could affect. These are interview findings pending verification. I have not tested the controls or assigned risk ratings.

## Findings by asset

| Weakness I found | Assets it affects |
| --- | --- |
| Some employees reuse passwords across systems. | RH-01 · EHR and RH-04 · Email, if passwords are shared across these accounts |
| Multifactor authentication is enabled for email but does not yet cover every EHR account. | RH-01 · EHR and RH-06 · Patient and billing records |
| Late HR notifications have left former employees’ accounts active for several days. | RH-01 · EHR and RH-04 · Email, depending on prior access |
| IT runs nightly backups, but the last full recovery test was about nine months ago. Current recovery time is unknown. | RH-01 · EHR and RH-06 · Patient and billing records |
| The billing vendor’s last formal security review was about two years ago, at onboarding. | RH-05 · External billing service and RH-06 · Patient and billing records |
| Some older staff laptops are not fully encrypted. | RH-03 · Dell Windows staff laptops and any RH-06 records stored locally |
| IT has not fully updated its inventory in about six months. Some software versions and vendor details may be outdated. | RH-01 through RH-06 · Inventory details across all six entries may need verification |
| Physicians have no dedicated offline access to medication histories during an EHR outage. | RH-01 · EHR and RH-06 · Patient and billing records |
| The patient portal and billing service both rely on the central EHR database. A prolonged outage could disrupt all three services. | RH-01 · EHR, RH-02 · Patient portal and RH-05 · External billing service |
| All clinics share three spare laptops, which may be insufficient if several devices fail at once. | RH-03 · Dell Windows staff laptops |
| After an outage, staff re-enter paper records without a standard checklist or required second review. Entries could be missed or duplicated. | RH-01 · EHR and RH-06 · Patient and billing records |

## Google Sheets screenshots

Select either image to open it at full size.

**Findings 1–5 · Account access, recovery testing and vendor review**

[![Day 2 rows 2–6 showing the first five findings and associated assets](./day-2-findings-1.jpg)](./day-2-findings-1.jpg)

**Findings 6–11 · Laptop encryption, inventory and clinic downtime**

[![Day 2 rows 7–12 showing the remaining six findings and associated assets](./day-2-findings-2.jpg)](./day-2-findings-2.jpg)

## Evidence I would request next

- The latest recovery test report, including the time it took to restore access.
- EHR multifactor authentication coverage and a sample of account closure records matched to departure dates.
- The billing vendor’s latest security review and a list of the patient data it can access.

*Fictional case study adapted from Nicole Enesse’s GRC For Mere Mortals workbook.*
