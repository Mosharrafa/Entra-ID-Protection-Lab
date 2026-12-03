# Interview walkthrough and SC-300 practice

[Back to lab](../README.md)

## 60-second walkthrough

> I set up two risk-based Conditional Access policies in a hybrid Microsoft Entra lab. One targeted high user risk with MFA and secure password change. The other targeted medium or high sign-in risk with MFA. I kept both in Report-only. I generated a test sign-in from an anonymous network and found an Anonymous IP address detection and Medium user risk. I initiated user session revocation from the risky-user pane. In a follow-up I would match the detection to a specific request, read each named policy result, and verify reauthentication from the same browser session before claiming containment.

## Five-minute demo

| Time | What to show | What to explain |
| --- | --- | --- |
| 0:00–1:00 | Architecture and evidence table | Separate the login result, risk detection, and policy decision. |
| 1:00–2:00 | Both policy screenshots | Explain the two thresholds, Report-only state, and exclusion count. |
| 2:00–3:00 | Anonymous IP evidence | Show what the detector surfaced and explain how to correlate the event. |
| 3:00–4:00 | Containment and verification plan | Explain session revocation, app behavior, and risk clearance as separate checks. |
| 4:00–5:00 | JSON templates and rollout | Explain the pilot group, tenant-specific IDs, drift checks, and rollback. |

## Technical scenario questions

1. **A login succeeded and Entra flagged an Anonymous IP address. Can both be true?**  
   Yes. Success is the authentication outcome. Anonymous IP is a risk signal. Check the matched request, the authentication method and source, and the named policy results.

2. **The account is Medium risk, while the user-risk policy targets High. Would it require a password change?**  
   Medium does not meet the policy's threshold. The sign-in can have its own risk level and match the separate sign-in policy. In the lab, Report-only meant neither policy enforced its grant.

3. **An MFA prompt appeared with both new policies in Report-only. How would you explain it?**  
   Review Authentication Details and the enforced policy results for the same sign-in. The prompt can come from another policy or authentication requirement. A prompt alone does not prove either new policy caused it.

4. **Where would you look if the overview says Conditional Access was Not applied?**  
   Open the exact interactive sign-in and inspect the named policy under Report-only. If it did not apply, check subject scope, target resource, risk at evaluation time, and any exclusions. Match timestamps and identifiers to the detection.

5. **The detection appears four minutes after sign-in. How do you prove they belong together?**  
   Use activity time rather than report appearance time, plus request or correlation identifiers when available. IP and app context can corroborate the match. Avoid attributing a detection to one request based on proximity alone.

6. **How would you verify that Revoke sessions worked?**  
   Record the action and check the audit record. Use the same browser session to make a protected request and observe reauthentication or denial. Token refresh, CAE support, and app-owned sessions can affect the result.

7. **Will session revocation clear the user's risk?**  
   Check access and risk state separately. Revocation disrupts session continuity. Risk clearance depends on the applicable remediation or analyst decision.

8. **When would you confirm compromise or clear the risk?**  
   Confirm only with evidence sufficient for the incident playbook. If the user and activity are verified as legitimate, record the reason and use the appropriate safe or dismissal action. For either decision, review the surrounding detections.

9. **A synced user can do MFA but can't complete secure password change. Where do you look?**  
   Check policy targeting, authentication registration and the actual recovery path. Review writeback configuration, connectivity and permissions, AD password policy, and relevant directory logs. Validate recovery using the synced identity.

10. **Why test emergency access separately?**  
    A mistaken rule can affect all everyday admin accounts. Test dedicated emergency-access identities, confirm the intended exclusions, and audit their use.

11. **A deployment already has a similar policy. How should an automation pipeline behave?**  
    Resolve the managed policy by its recorded ID, read and compare it, and apply a reviewed change only when needed. Verify the resulting scope and state. Repeating creates can duplicate controls.

12. **How would you choose between password change and adaptive risk remediation?**  
    The case study's user-risk policy uses MFA plus secure password change. For new deployments, assess Microsoft’s adaptive remediation control so both password and passwordless recovery paths are considered, then pilot each path.

13. **What would you say if asked whether the project proved a real compromise or production recovery?**  
    It demonstrated a risk detection and a manual containment action in a lab. Exact policy evaluation, old-session access after revocation, and hybrid recovery during risk enforcement each require their own verification.

14. **A passwordless user reaches High user risk. Why doesn't a required password change help?**  
    There is no password to change. Microsoft's **Require risk remediation** control covers both password-based and passwordless users. During a passwordless rollout, Microsoft notes you may need separate policies for a period.

15. **A user is assigned to a policy with Require risk remediation and another with Require password change. What happens?**  
    They conflict. Microsoft documents that Require risk remediation overrides Require password change and Block overrides all others. Assign each user to only one of these at a time.

16. **Can you use Require risk remediation for guest users?**  
    No. It isn't supported for external and guest users because session revocation isn't supported for them. Plan another control for guests, such as MFA, a block or an administrator process.

17. **A new employee is blocked by the sign-in risk policy. What is the likely gap?**  
    Users who haven't registered for MFA can be blocked by a sign-in risk policy and need administrator help. Make MFA registration happen before the risk policy applies.

18. **The tenant still has the legacy ID Protection risk policies. What do you do?**  
    Microsoft's documentation lists October 1, 2026 as their retirement date. Create equivalent Conditional Access policies in Report-only, test them, enable them, then disable the legacy policies.

19. **Staff on a legitimate privacy VPN keep triggering Anonymous IP detections. How do you respond?**  
    Investigate before dismissing. Marking known corporate egress IPs as trusted named locations improves ID Protection's accuracy. Use targeted exclusions only with a recorded reason, and don't turn the detection off.

20. **After a Tor test, Risky users shows nothing. What do you check?**  
    Real-time detections can take roughly 5 to 10 minutes to appear in reports. Confirm the sign-in was interactive and successful, clear log filters, and check licensing for the details you expect.

21. **What is the difference between "Anonymous IP address" and "Activity from anonymous IP address"?**  
    They are separate detections. "Anonymous IP address" is a real-time sign-in detection. "Activity from anonymous IP address" is an offline detection from Microsoft Defender for Cloud Apps. Name the exact one in an investigation.

## Similar hands-on labs

| Exercise | Steps | Passing evidence |
| --- | --- | --- |
| **Policy scope simulation** | In an isolated tenant, use Conditional Access **What If** with the pilot identity, a target resource, platform and client type. Supply a risk condition where the simulator supports it. Compare with an excluded identity. | Simulation output identifies the expected policy scope or the reason it does not apply. Record it as simulation evidence. |
| **Report-only sign-in review** | Perform an ordinary test sign-in, then open its authentication details and named Report-only results. Compare with a correlated risk event if one is available. | Explain the difference between authentication outcome, detection, and each policy result. |
| **Existing-session containment** | Open a protected app as a disposable user, record the time, revoke sessions from a separate admin session, and check the existing app session again. | Audit evidence plus observed reauthentication or denial, with elapsed time and app. |
| **Hybrid password remediation** | In a disposable pilot, verify MFA registration and writeback. Use Microsoft’s documented risk simulation and recovery guidance to exercise the user-risk policy under approved lab enforcement, then verify authentication against AD. | Record risk and policy outcomes, secure password change, and successful validation in the authoritative directory. |
| **Policy-as-code rollout** | Review the JSON, inject private object IDs, deploy to a sandbox in Report-only, and retrieve the policy for comparison. Repeat a no-change run. | One managed policy per template, correct state and scope, and a clean second-run diff. |

## SC-300 practice questions

**1. A particular sign-in looks suspicious. Employees should complete MFA when the sign-in risk is Medium or High. Which condition fits?**

- A. User risk
- B. Sign-in risk
- C. User action
- D. Device platform

**Answer: B.** The decision applies to the individual login.

**2. You want to observe the impact of a risk policy before applying its MFA grant. Which state fits?**

- A. On
- B. Off
- C. Report-only
- D. Require password change

**Answer: C.** Read the result for the named policy in the sign-in's details.

**3. An analyst clicked Revoke sessions. What evidence best validates the effect on an existing browser session?**

- A. A successful new login in another private window
- B. The sign-in's country
- C. A protected request in the same session now requires reauthentication
- D. The configured user-risk threshold

**Answer: C.** The protected request tests continuity of the old session directly.

**4. A synced test account can complete MFA but the new cloud-initiated password never reaches on-premises AD. Which integration should you verify?**

- A. SAML signing certificate
- B. Password writeback
- C. Named locations
- D. Application assignment

**Answer: B.** Writeback carries the reset or change back to on-premises AD in supported hybrid flows.

Review the [official SC-300 study guide](https://learn.microsoft.com/en-us/certifications/resources/study-guides/sc-300), [What If tool](https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool), [simulate risk detections](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-simulate-risk), and [risk-based remediation](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-remediate-unblock).
