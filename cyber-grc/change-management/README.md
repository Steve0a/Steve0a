# PwC US Cyber Security Consulting | IT controls review

**Forage job simulation** · Steve Oduro-Amoyaw · December 2026

**One of seven accounts could both develop and release software.** I recommended resolving that access conflict first, then checking past releases for evidence of independent approval.

[Excel work sample](evidence/Access-review.xlsx) · [Forage certificate](evidence/PwC-Forage-Certificate.pdf) · [Completion screenshot](evidence/Forage-completion.jpg)

## Business problem

A fictional company preparing to go public needed to know whether its controls could prevent unauthorized payments and software changes. The compliance manager needed to decide which risks to address first and what evidence would show that each fix worked.

## Datasets and evidence

| Input | Scope | What I checked |
|---|---|---|
| Developer and deployment access lists | 4 active accounts on each list, 7 distinct IDs | Could anyone develop and deploy the same change? |
| Emergency change record | 1 sampled production change | Did the record show both approvals within the required time? |
| Payroll procedures and walkthrough | Written policy and simulated interview | Did the team verify the final design against business requirements? |
| Purchasing and payment procedure | Request through check signing | Could one person influence vendor selection and authorize payment? |

## Methodology

1. **Map the payment process.** I traced each handoff from purchase request to payment and identified where authorization or an independent check was missing.
2. **Compare policy with practice.** I used follow-up questions to distinguish an undocumented configuration process from a design review the payroll team said it skipped.
3. **Test approval timing.** I compared the deployment date with the IT director’s 24-hour deadline and the change advisory board’s five-day deadline. I checked the approver and date for each sign-off.
4. **Match accounts in Excel.** I checked each active developer ID against the entire deployment list using `COUNTIF`. This catches matches even when the lists are sorted differently.

### Excel access test

![Excel example showing U02 on both lists and one flagged conflict](evidence/Access-review-preview.png)

The [workbook](evidence/Access-review.xlsx) uses fictional IDs to demonstrate the test. The two lists are independent. In cell C6, the formula checks whether the developer in A6 appears anywhere in B6 through B9.

```excel
=IF(A6="","",IF(COUNTIF($B$6:$B$9,A6)>0,"Conflict","Clear"))
```

**Try the retest.** Change B9 from U02 to U08. The conflict count should drop from one to zero.

## Results

I summarized **two change-control exceptions and one payroll design gap** in a one-slide management briefing.

| Finding | Evidence | Business risk |
|---|---|---|
| Conflicting access | One account held both development and deployment permissions. | A developer could bypass independent review. Access alone cannot establish misuse. |
| Emergency approval | The sampled record lacked dated evidence for both required approvals. | Management could not verify timely oversight. The record alone cannot establish whether approvals were late. |
| Payroll design review | The team accepted initial requirements without checking the final design against them. | A payroll error could reach production undetected. |

In a separate purchasing review, I flagged a coordinator’s ability to help select a supplier and sign the related check. I also identified a shared ledger login that made invoice validation difficult to trace.

## Recommendations

| Owner | Action | How to verify the fix |
|---|---|---|
| Access administrator | Confirm the required role, remove conflicting access and review recent deployments. | Rerun the comparison monthly and inspect release logs for independent review. |
| Change manager | Retrieve the approval log and board minutes. Review overdue approvals daily. | Compare timestamps with deployment times on a wider sample. |
| Payroll owner | Sign off on the final design before release. | Sample releases for signed requirements and test results. |
| Finance lead | Separate purchasing from check signing, require individual logins and match orders, receipts and invoices. | Trace a payment through approval and independent bank reconciliation. |

These recommendations were proposed in the simulation. Implementation and business impact were outside its scope.

## Completion evidence

[View the official certificate issued to Steve O A](evidence/PwC-Forage-Certificate.pdf) · [View the Forage program](https://www.theforage.com/simulations/pwc-us/cybersecurity-consulting-sr1m)

<details>
<summary>View confirmation of all four completed tasks</summary>

![Forage confirmation of all four completed simulation tasks](evidence/Forage-completion.jpg)

</details>

This was a self-paced fictional exercise. AI assisted with analysis, writing and file preparation. The public workbook recreates the access test with invented IDs. The original simulation materials and submissions remain private.

[GitHub profile](../../README.md) · [Project walkthroughs](../../PROJECTS.md)
