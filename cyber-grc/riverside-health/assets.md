# Riverside Health | Day 1 asset inventory

[Back to the project overview](./README.md)

I reviewed six assets and documented who uses them, what information they handle and how an outage could affect the clinics. The device names and software versions are fictional examples for this case study.

[Open the Day 1 inventory in Google Sheets](https://docs.google.com/spreadsheets/d/1saEhxNBrX5C-0qobkAJlJcTSy-nErHbEY_4Q7uFTmQY/edit?gid=830431783#gid=830431783)

| Asset and example configuration | Business use and potential outage impacts | Data handled |
| --- | --- | --- |
| **RH-01 · Electronic health record (EHR)**<br><br>Server RH-EHR-APP01, Windows Server 2022, ClinicChart v6.2 | Outpatient physicians review medication histories and nurses document visits.<br><br>1. Physicians may delay prescribing while verifying allergies.<br>2. Nurses may need to chart on paper.<br>3. Clinics may reschedule visits.<br>4. Billing staff may wait for signed encounter notes before submitting claims. | Patient histories, allergies, medication lists and encounter notes |
| **RH-02 · Patient portal**<br><br>Web server RH-PORTAL-01, PatientConnect v4.3 | Patients review results and exchange messages with their care team.<br><br>1. Patients may wait longer for results.<br>2. Nurses may receive more calls.<br>3. Front-desk staff may spend more time routing requests.<br>4. Follow-up appointments may be delayed. | Test results, patient messages and appointment details |
| **RH-03 · Dell Windows staff laptops**<br><br>Check-in PC RH-FD-LT01 and nursing PC RH-RN-LT01, Dell Latitude 5450, Windows 11 Pro 24H2 | Receptionists verify coverage and nurses record vital signs.<br><br>1. Check-in queues may grow.<br>2. Nurses may have to re-enter handwritten observations.<br>3. Physicians may start visits late.<br>4. Unverified insurance details may delay claims. | Patient identifiers, insurance details and vital signs viewed or entered on the device |
| **RH-04 · Third-party email service**<br><br>Hosted mail service RH-MAIL-01, MailDesk client v5.4 | Clinic coordinators communicate with patients, vendors and external contacts.<br><br>1. Appointment changes may go unnoticed.<br>2. Staff may have to call patients individually.<br>3. Vendor support requests may stall.<br>4. Billing disputes may take longer to resolve. | Appointment notices, billing inquiries and vendor correspondence |
| **RH-05 · External billing service**<br><br>Vendor gateway RH-CLM-01, ClaimBridge v3.8 | Billing specialists submit claims and track payer responses.<br><br>1. Unsubmitted claims may accumulate.<br>2. Staff may miss filing deadlines during a prolonged outage.<br>3. Reimbursements may arrive late.<br>4. Finance staff may struggle to forecast cash receipts. | Insurance member IDs, service codes, charges and claim status |
| **RH-06 · Patient and billing records**<br><br>Database server RH-DATA-01, SQL Server 2022, databases RH_Clinical and RH_Billing | Physicians use prior findings for care decisions and billing staff reconcile payments.<br><br>1. Physicians may need to repeat assessments.<br>2. Nurses may be unable to confirm prior follow-up instructions.<br>3. Billing staff may postpone claim corrections.<br>4. Finance staff may delay account reconciliation. | Clinical notes, diagnoses, invoices and payment histories |

## Original spreadsheet screenshot

[![Riverside Health inventory covering the EHR, patient portal, staff laptops, email, billing service and patient records](./day-1-assets.webp)](./day-1-assets.webp)

## Business insight

A billing outage can slow cash receipts even while physicians continue seeing patients. I would ask the billing lead how the team tracks unsent claims and which filing deadlines come first.

## Questions for the IT lead

1. Which services run on clinic servers, and which are hosted by vendors? Can we verify names and versions against the device inventory and vendor records?
2. If the EHR goes offline, can physicians still retrieve medication histories? Do the portal and billing service depend on the same database?
3. Which workstations have spares, and how do staff reconcile paper entries after service returns?

*Case source — Nicole Enesse, GRC For Mere Mortals, Complete Your First GRC Risk Assessment in 3 Days. Riverside Health is fictional.*

