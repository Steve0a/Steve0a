# Can one person develop and release the same change?

**PwC US Cyber Security Consulting job simulation on Forage** · December 2026  
Fictional client exercise · Excel, IT general controls, risk assessment and management reporting

I compared four developer accounts with four accounts authorized to deploy software. One account held both roles. That access could allow a change to bypass independent review. The lists alone could not establish whether anyone had done so.

## How I tested the controls

| Step | What I checked | What I recommended |
|---|---|---|
| 1. Trace a payment | I followed a purchase from request to check signing. A purchasing coordinator could help choose the vendor and sign the check. | Require independent authorization, match the order, receipt and invoice, then reconcile bank activity separately. |
| 2. Walk through payroll | I compared written procedures with the simulated manager’s answers. The team did not check the final design against the agreed requirements before release. | Require the payroll owner to review and sign off on the design. Sample later releases for evidence. |
| 3. Test emergency approval | I compared one deployment with two approval deadlines. The record did not demonstrate director approval within 24 hours or board approval within five days. | Request the dated approval log and board minutes. Have a reviewer follow up on overdue approvals daily. |
| 4. Check access | I matched every active developer ID against the deployer list in Excel. Eight memberships represented seven distinct IDs. | Confirm the account’s required role, remove the conflict, inspect recent deployments and repeat the comparison. |

## How the Excel test works

The example below uses invented identifiers. Column A contains developers and column B contains deployers. In C2, I check whether the developer appears **anywhere** in the deployer list, then fill down.

```excel
=IF(COUNTIF($B$2:$B$5,A2)>0,"Conflict","Clear")
```

| A · Developer | B · Deployer | C · Developer check |
|---|---|---|
| U01 | U06 | Clear |
| U02 | U05 | Conflict |
| U03 | U07 | Clear |
| U04 | U02 | Clear |

**What I reported to management**  
I summarized two change-control exceptions and one payroll design gap on a single slide. My first priority was to resolve the access conflict. For the approval issue, I requested dated records before concluding an approval was late or absent.

**Scope**  
This was a self-paced [Forage simulation](https://www.theforage.com/simulations/pwc-us/cybersecurity-consulting-sr1m) using fictional evidence. AI assisted with analysis, writing and file preparation. The recommendations were proposed in the simulation. The original training materials and submissions are kept private.

[Back to the Cyber GRC portfolio](../../README.md)
