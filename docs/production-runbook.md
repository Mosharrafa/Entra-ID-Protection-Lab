# Production rollout and incident response

[Back to lab](../README.md)

## Scenario

A medium-risk login accesses a finance app. The employee reports that they were working at the time, but they cannot identify the device or network in the event. The SOC owns the investigation. IAM owns Conditional Access and session controls. The help desk verifies the user through an approved channel. In a hybrid organization, the directory team owns on-premises recovery and writeback.

## Roll out risk policies in stages

| Stage | What the team does | What the team checks |
| --- | --- | --- |
| Prepare | Confirm P2 entitlements for in-scope users, MFA registration, dedicated emergency-access accounts, and hybrid recovery. Review existing enabled and Microsoft-managed policies for overlap. | Document owners, exclusions, recovery tests, and current policy state. |
| Observe | Create separate user-risk and sign-in-risk policies in Report-only. Route sign-in and risk telemetry to approved monitoring and restrict access to the data. | Review the named results by user, app, platform, and client. Investigate exceptions and unexpected affected groups. |
| Enforce on a pilot | Use an approved group across representative apps and identity types. Use a nonprivileged synced test account for password-remediation checks. | Verify sign-in challenge, a real supported secure password change if applicable, successful password writeback, and usable emergency access. |
| Expand incrementally | Add users in rings. Coordinate with support and document a rollback owner and procedure. | Track remediation completion, support volume, unexpected lockouts, and exceptions. Stop expansion when thresholds are exceeded. |

For sign-in risk, Microsoft recommends MFA at Medium or High and recommends evaluating sign-in frequency for reauthentication. For high user risk, evaluate the current **Require risk remediation** control, authentication strength, and required session settings. Review password-based and passwordless paths separately. For a synced password-based test account, verify MFA registration and password writeback prerequisites before enforcing recovery.

References: [risk policy recommendations](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies), [emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access), and [Report-only results](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only).

## Investigate the detection

1. **Find the event.** Open Risk detections and capture the detection type, risk details, activity time, IP, request or correlation identifiers where available, and linked sign-in. Keep these values in the private incident record.
2. **Separate the three outcomes.** Note the sign-in result, the sign-in's risk state and level, and the account's user risk state and level. Review Authentication Details and Conditional Access for the same request.
3. **Add context.** Compare the device and app to known activity. Look for other suspicious sign-ins, significant account changes, or signs of mailbox and application persistence. Verify the user's account of the event through an approved independent channel.
4. **Decide and record.** If evidence supports compromise, follow the incident playbook and use **Confirm compromised** when appropriate. If investigation confirms activity was legitimate, use the applicable safe or dismissal action with a recorded reason. Review other detections for the same identity first.

See [ID Protection reports](https://learn.microsoft.com/en-us/entra/id-protection/concept-risk-reports), [risk feedback](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-risk-feedback), and [remediate and unblock](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-remediate-unblock).

## Contain and verify

1. **Contain access.** Depending on severity and the playbook, restrict the affected identity and revoke sessions. Coordinate account controls with the directory that owns the identity. Record actor and timestamp and locate the audit record where available.
2. **Validate revocation against existing access.** Reopen a protected resource from the same browser session and note when it requires reauthentication or rejects the request. Different clients and app sessions can respond at different times. If a critical application maintains its own session, determine whether it needs separate revocation.
3. **Recover credentials and check persistence.** Use the approved reset or secure password change process, verify writeback for affected synced identities when applicable, and review registered MFA methods, app grants, or application-specific changes that could preserve access.
4. **Verify recovery and hand off.** Confirm the expected risk state and healthy sign-in independently. Document checks, actions, timestamps, and unresolved indicators before closing the case.

**Rollback example.** A pilot user cannot complete secure password change. Pause expansion and restore the affected pilot policy to its previously approved state if recovery is blocked. Review registration and writeback before retrying. Keep the incident containment decision separate from the policy rollback.

See [revoke user sessions](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0), [revoke user access](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access), and [SSPR writeback](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-writeback).
