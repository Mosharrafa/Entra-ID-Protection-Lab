# Microsoft Entra ID Protection Lab: Risk-Based Conditional Access
<img width="1286" height="627" alt="image" src="https://github.com/user-attachments/assets/4c6af167-691d-4b63-943e-9867a7e098f0" />


**Lab 4 of my IAM portfolio.** It builds on the hybrid tenant from [Lab 1: Hybrid Identity Lab (AD + Entra ID)](https://github.com/Mosharrafa/Hybrid-Identity-Lab-AD-Entra). See also [Lab 2: Entra PIM](https://github.com/Mosharrafa/Entra-PIM-JIT-Access-Lab) and [Lab 3: Entra SAML SSO](https://github.com/Mosharrafa/Entra-SAML-SSO-Lab).


**Follow-up:** [Lab 4.1: Entra ID Protection Validation](https://github.com/Mosharrafa/Entra-ID-Protection-Validation-Lab) verifies the policy match, session revocation and password writeback items listed as not yet verified below.


I configured two risk-based Conditional Access policies in a hybrid Microsoft Entra lab, generated an anonymous-network sign-in with Tor Browser, and investigated what Entra ID Protection detected. The sign-in succeeded. Entra flagged an **Anonymous IP address** risk event and marked the lab user **Medium risk / At risk**. I then initiated **Revoke sessions** from the risky-user pane. This write-up separates what I verified from what I would still test.

[Evidence](#evidence-and-results) · [How this works in production](#how-this-works-in-production) · [Policy JSON](policies/README.md) · [Production runbook](docs/production-runbook.md) · [Interview and SC-300 practice](docs/interview-and-sc300.md) · [References](#references)

## At a glance

| | |
| --- | --- |
| **What I built** | Two separate Conditional Access risk policies, both in Report-only: High user risk, and Medium or High sign-in risk |
| **What I tested** | A sign-in to Microsoft My Profile from Tor Browser with a synced lab user, completed with Microsoft Authenticator |
| **What Entra showed** | Sign-in **Success**, risk event **Anonymous IP address**, user risk **Medium**, risk state **At risk** |
| **What I did next** | Initiated **Revoke sessions** for the risky user |
| **Not yet verified** | Which named policy matched the request, enforcement, password writeback during risk remediation, and re-authentication of the old browser session |

## Goal and scenario

The lab answers three questions an IAM analyst faces after a suspicious login:

1. **What did Entra detect?** Inspect the account and identify the risk signal.
2. **What would the access policy do?** Check which risk threshold and access requirement apply.
3. **What can an administrator do now?** Start containment and collect evidence that it took effect.

**Scenario.** A finance employee signs in successfully. Entra flags an anonymous source IP. The organization needs to investigate, decide whether to contain the account, and avoid forcing password changes on every unusual sign-in.

## Why this matters

Passwords and basic MFA don't tell you whether a given sign-in looks like the real employee. Microsoft Entra ID Protection scores each sign-in and each account for risk using Microsoft's threat intelligence and machine learning. Conditional Access can then react to that score, for example by asking for MFA only when the risk is Medium or High. That keeps normal sign-ins smooth and puts friction where it matters.

## Environment and flow

An isolated Microsoft Entra ID P2 trial tenant was linked to on-premises Active Directory through Microsoft Entra Connect. The lab used a synced test identity, Microsoft Authenticator, a separate administrator session and an anonymous-network sign-in. Password writeback from Lab 1 provides context for a future password-remediation test.

```mermaid
flowchart TD
    A[Test user signs in] --> B[Entra records the sign-in outcome]
    A --> C[ID Protection evaluates risk signals]
    C --> D["Conditional Access evaluates risk (Report-only)"]
    C --> E["Analyst reviews the risk event and user state"]
    B --> E
    E --> F[Admin initiates session revocation]
```

| Term | What it means here |
| --- | --- |
| **Sign-in risk** | Entra's estimate that a particular sign-in isn't authorized by the identity owner. A suspicious source IP is one possible signal. |
| **User risk** | Entra's estimate that the identity itself is compromised. Detections can feed this account-level score. |
| **Real-time vs offline detection** | Real-time detections can be acted on during the sign-in. Offline detections are found after it. |
| **Report-only** | The policy is evaluated and recorded but not enforced. |

## Policy configuration

I created each policy separately under **Conditional Access → Policies → New policy**.

| Setting | High User Risk | Medium & High Sign-in Risk |
| --- | --- | --- |
| Policy name | `ID Protection - High User Risk` | `ID Protection - Medium & High Sign-in Risk` |
| Included identities | All users | All users |
| Exclusions | One user excluded | One user excluded |
| Target resources | All resources | All resources |
| Risk condition | **User risk** = High | **Sign-in risk** = Medium or High |
| Grant controls | Require MFA **and** password change | Require MFA |
| State | Report-only | Report-only |

**Why two policies.** Microsoft recommends separate policies for each risk condition. A sign-in that looks odd can call for extra authentication. A high-risk account can need a stronger recovery step such as a secure password change. Combining both conditions in one policy would require both to be true at once.

**Why an exclusion.** I excluded one account to keep a recovery path. In production this must be a dedicated, tested emergency-access identity.

**Current Microsoft guidance.** Microsoft recommends the **Require risk remediation** control for High user risk, because it covers both password and passwordless users, applies an authentication strength and sets sign-in frequency to every time. My lab used the documented **MFA + password change** configuration. Microsoft's documentation also lists **October 1, 2026** as the retirement date for the legacy risk policies inside ID Protection, which is why these policies live in Conditional Access. See the [references](#references).

## Lab walkthrough

### 1. Create the user-risk policy
Set **Conditions → User risk → High**. Under **Grant**, select **Require multifactor authentication** and **Require password change**, with all selected controls required. Save in **Report-only**.

### 2. Create the sign-in-risk policy
Set **Conditions → Sign-in risk → Medium and High**. Under **Grant**, select **Require multifactor authentication**. Save in **Report-only**.

### 3. Generate and investigate a lab sign-in
1. I signed in to Microsoft My Profile with the synced lab identity from a Tor Browser session. The sign-in completed after an Authenticator challenge.
2. In **Monitoring & health → Sign-in logs → User sign-ins (interactive)**, the lab user's My Profile sign-ins appeared as successful.
3. In **ID Protection → Risky users**, the account showed **Medium** user risk and **At risk**. Its timeline included **Anonymous IP address**.
4. To tie a detection to one request, open **Risk detections**, compare activity time and IP against the sign-in, and use the Request ID or Correlation ID. Then open that sign-in's **Report-only** tab and **Authentication Details** to see which policy matched.

The sign-in list showed **Conditional Access = Not applied**. That column doesn't show the result of a Report-only policy, so it doesn't prove either named policy did or didn't match. The Authenticator prompt was observed, but I haven't established which requirement caused it.

### 4. Initiate containment
I selected **Revoke sessions** on the risky user's details page. This is a user-level action. Microsoft documents it as invalidating refresh tokens and browser session cookies, with a possible delay. Already-issued access tokens and app-owned sessions can behave differently depending on the application and Continuous Access Evaluation support.

## Evidence and results

| Claim | Evidence | Status |
| --- | --- | --- |
| Sign-in risk policy configured | [Policy details](evidence/01-sign-in-risk-policy.png) | Shown: Medium and High, MFA, Report-only |
| User risk policy configured | [Policy details](evidence/02-user-risk-policy.png) | Shown: High, MFA + password change, Report-only |
| Entra surfaced an anonymous network signal | [Risk event](evidence/03-anonymous-ip-detection.png) | Shown: Anonymous IP address, Medium |
| Test identity had account-level risk | [Risky users columns](evidence/04-user-risk-state.png) | Shown: At risk, Medium |
| Revoke sessions initiated | Operator notes | Recorded, no screenshot |
| Named policy matched a specific request | Per-policy Report-only result | Pending |
| Enforcement, writeback during remediation, old-session re-authentication | Controlled follow-up test | Pending |

Screenshots are excerpts. Tenant and account identifiers, IP addresses, request IDs and timestamps are cropped out or removed. A risk detection is a signal to investigate, not proof of a real compromise.

## What the result means

- **Success and risk can both be true.** A login can succeed and still carry a risk signal, because authentication outcome and risk are separate questions.
- **"Anonymous IP address" is a real-time sign-in detection.** Microsoft lists a different offline detection called "Activity from anonymous IP address", so the detection name matters when investigating.
- **Thresholds matter.** The lab user's account-level risk was Medium, which is below the High threshold of the user-risk policy, so that policy would not apply. The sign-in-risk policy's threshold includes Medium, so it is the policy that could match a Medium-risk sign-in. Whether it matched this specific sign-in is not yet verified: the sign-in's own risk level and the Report-only result for that request are still to be checked.
- **Reports can lag.** Microsoft says real-time detections can take 5 to 10 minutes to appear in reports.

## How this works in production

Picture a 5,000-user hybrid organization. Identity engineering owns the policies and deploys them in rings. The SOC investigates detections and records its decision. The help desk verifies identity and handles recovery. The directory team owns on-premises recovery and password writeback.

**Rollout, not a switch.**

| Stage | What the team does |
| --- | --- |
| Prepare | Confirm P2 licensing for in-scope users, MFA registration, emergency-access accounts and hybrid password writeback. Review existing policies for overlap. |
| Observe | Create separate risk policies in Report-only. Review results by user, app, platform and client. Investigate unexpected matches. |
| Pilot | Enforce for an approved group across representative apps. Test a real secure password change with a synced, non-privileged account. |
| Expand | Add users in rings, track remediation completion and support volume, and stop expansion when thresholds are exceeded. |

**Prerequisites that cause real outages.**
- Users who aren't registered for MFA can be blocked by a sign-in risk policy and need administrator help, so registration comes first.
- For synced users, a required password change only works if password writeback is healthy. On-premises password policy, such as minimum password age, can also block it.
- Keep emergency-access accounts excluded and tested, and review exclusions regularly.

**Two different incident paths.**
- *Suspicious login from a known employee:* correlate the event, device and authentication details, confirm with the user through an independent channel, and record why it is legitimate before clearing risk.
- *Credible compromise:* preserve evidence, revoke sessions, reset credentials at the authoritative directory, review MFA methods and persistence, and verify recovery before restoring access.

**Policy as code.** Large organizations don't click through the portal for every tenant. They keep reviewed policy definitions as JSON in version control, resolve group and emergency-access IDs per tenant, and deploy through Microsoft Graph from a pipeline using an approved identity. Report-only first, then a pilot, then wider enforcement, with a drift check and a documented rollback.

```json
{
  "displayName": "ID Protection - High User Risk - Pilot",
  "state": "enabledForReportingButNotEnforced",
  "conditions": {
    "clientAppTypes": ["all"],
    "applications": { "includeApplications": ["All"] },
    "users": {
      "includeGroups": ["<PILOT_GROUP_OBJECT_ID>"],
      "excludeUsers": ["<EMERGENCY_ACCESS_USER_OBJECT_ID>"]
    },
    "userRiskLevels": ["high"]
  },
  "grantControls": {
    "operator": "AND",
    "builtInControls": ["mfa", "passwordChange"]
  }
}
```

`enabledForReportingButNotEnforced` is Report-only. The lab policies were created in the portal and the templates in [`policies/`](policies/README.md) were validated only as JSON. I did not deploy them. See the [production runbook](docs/production-runbook.md) for the full rollout and incident-response steps.

## Limitations and next steps

- **Per-policy result.** Open the matched sign-in's Report-only tab and record which policy applied and why.
- **Revocation.** Capture the audit record, then test the same existing browser session against a protected resource after revocation. A fresh private login can't show whether the old session stopped working.
- **Enforcement on a pilot.** Turn one policy on for a test group, confirm the challenge, and confirm a break-glass account still works.
- **Hybrid remediation.** Test a secure password change for a synced user and confirm writeback to AD.
- **Newer control.** Try **Require risk remediation** with an authentication strength and sign-in frequency, and compare it with MFA + password change.

## What I learned

- Authentication outcome, sign-in risk and user risk answer different questions.
- The overview "Conditional Access" column is weaker evidence than a named Report-only result for the specific sign-in.
- A containment action needs a verification step: an audit record plus a before-and-after request through the same session.
- Before enforcing High user risk in a hybrid environment, validate MFA readiness, emergency access and password writeback with a small cohort.

## References

- [What is Microsoft Entra ID Protection?](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- [Risk detection types and levels](https://learn.microsoft.com/en-us/entra/id-protection/concept-risk-detection-types)
- [Risk detections and event types](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-risks)
- [Risk-based access policies](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-policies)
- [Configure and enable risk policies](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
- [Conditional Access: user risk policy](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-risk-based-user)
- [Conditional Access Report-only mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)
- [Remediate risks and unblock users](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-remediate-unblock)
- [Emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [Revoke sign-in sessions (Microsoft Graph)](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0)
- [Create a Conditional Access policy (Microsoft Graph)](https://learn.microsoft.com/en-us/graph/api/conditionalaccessroot-post-policies?view=graph-rest-1.0)
