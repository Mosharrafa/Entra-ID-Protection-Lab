# Conditional Access policy JSON

[Back to lab](../README.md)

These are sanitized, parameterized Microsoft Graph v1.0 request bodies. The lab policies used All users and were created in the portal. These examples use a pilot group, All resources, and **Report-only** to illustrate an initial rollout. They were validated as JSON locally. Live deployment was outside this lab.

| Template | Intended behavior if later enforced |
| --- | --- |
| [high-user-risk.report-only.json](high-user-risk.report-only.json) | High user risk requires MFA and secure password change. |
| [medium-high-sign-in-risk.report-only.json](medium-high-sign-in-risk.report-only.json) | Medium or High sign-in risk requires MFA. |

## What each field does

| JSON field | Purpose |
| --- | --- |
| `state` | `enabledForReportingButNotEnforced` keeps the policy in Report-only. |
| `conditions.users` | Targets an approved pilot group and excludes dedicated emergency-access identities. |
| `conditions.applications.includeApplications` | `["All"]` targets all resources. |
| `conditions.clientAppTypes` | `["all"]` covers all client app types without selecting individual types. |
| `userRiskLevels` / `signInRiskLevels` | Each template uses exactly one type of risk condition. |
| `grantControls` | `AND` makes both High User Risk controls mandatory. The sign-in policy specifies one control. |

Microsoft Graph requires `passwordChange` to be paired with `mfa` using `AND` for this user-risk design. It requires the user-risk condition, all applications, and no app exclusions or unrelated conditions. For adaptive remediation, design a separate policy configuration with `riskRemediation` and an appropriate authentication strength. Review its required session settings in the product guidance.

## Version control and deployment

1. Use **Download JSON** in the policy details pane for an internal snapshot, or retrieve the policy through Graph. Keep raw exports inside the approved environment. Public samples use placeholders for tenant-specific values.
2. Resolve the pilot group and emergency-access object IDs at deploy time. Confirm they exist in the intended tenant and include every approved emergency-access account. Keep credentials in the approved secret store, or use a managed identity where supported.
3. Validate the target tenant, scopes, risk thresholds, grants, and Report-only state before deployment. Require an approved diff. Use a deployment identity with the required Graph permissions and follow the API's delegated role requirements where relevant.
4. Create the policy with `POST https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies`. Record the returned policy ID privately. For an existing managed policy, compare the live configuration and use `PATCH /identity/conditionalAccess/policies/{id}` when a change is needed. A repeated POST can create duplicates.
5. Retrieve the live policy after deployment and compare it with the approved definition. Review Report-only outcomes and require a separate approval before moving a pilot to enforcement. If an enforced rollout causes unexpected denial, revert the affected policy to its approved prior state and verify restored access.

Sources: [Graph create policy](https://learn.microsoft.com/en-us/graph/api/conditionalaccessroot-post-policies?view=graph-rest-1.0), [Graph update policy](https://learn.microsoft.com/en-us/graph/api/conditionalaccesspolicy-update?view=graph-rest-1.0), [grant control requirements](https://learn.microsoft.com/en-us/graph/api/resources/conditionalaccessgrantcontrols?view=graph-rest-1.0), and [adaptive risk remediation](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-risk-based-user).
