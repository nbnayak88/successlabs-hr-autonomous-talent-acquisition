# Internal Apply via a Third-Party Hosted Platform with SF RCM and DPCS: EA Guide and ADR

Domains: Talent Acquisition, Integration Architecture. Dated 2026-12-03. Status: **Proposed**. Not yet validated in a tenant.

**Third-party hosted apply platform** means an externally hosted career site or apply flow that submits into SF RCM. Five examples: iCIMS, Avature, Eightfold AI, Beamery and Radancy. These are illustrative, not recommendations; each one's SuccessFactors integration and ability to meet B1 to B7 must be validated.

## Architecture Decision Record: ADR-001

| Field | Record |
| --- | --- |
| Title | Internal applications through a third-party hosted apply platform with SF RCM and DPCS 2.0 |
| Status | Proposed, awaiting design authority approval |
| Context | Employees without an internal candidate profile fail to apply on the platform. The profile appears only after SF login and DPCS acceptance. |
| Decision drivers | Privacy compliance, keep the hosted apply experience, one profile per person, standard before custom |
| Options | A remove internal DPCS; B just-in-time SSO redirect; C consent campaign; D consent by API; E external candidate workaround |
| Decision | Adopt **B** as target, with **C** now. Replace B with **A** only if Legal approves and the tenant test passes. |
| Rejected | D alone (does not create a profile); E (duplicates and audit exposure) |
| Benefits | Consent stays in SuccessFactors; the platform remains the apply experience |
| Trade-offs | First-time applicants take one detour; the apply platform must build pre-check and resume |
| Conditions | The apply platform confirms pre-check and return; Privacy approves; end-to-end test passes |
| Decision owner | Design authority (names to be confirmed) |
| Revisit when | Legal rules on A, the apply platform cannot deliver B, or SAP or the apply platform behaviour changes |

**Approval:** Approve / Approve with conditions / Reject. Signature and date: ______

## 1. Context and principles

The failure is a missing prerequisite record, not a fault in the apply form. SAP states that [internal candidates cannot be created by OData, only updated or exported](https://userapps.support.sap.com/sap/support/knowledge/en/2470861). The exact platform error and API calls are still to be confirmed.

**In scope:** internal applications through a third-party hosted apply platform into SF RCM. **Out of scope:** external applicants and the external DPCS.

| Principle | Implication |
| --- | --- |
| Privacy by design | No consent is assumed or written without a recorded user action |
| SuccessFactors is system of record | Profile and consent status are read from SF, not held as a separate truth in the apply platform |
| One person, one profile | No external profiles for employees |
| Standard before custom | Test configuration before building integration |
| No silent failure | Every blocked application tells the employee what to do next |

## 2. Current and target architecture

**Current:** the apply platform submits for an employee with no internal candidate profile, and the application fails. **Target:** the apply platform checks first and routes only the employees who are not ready.

```mermaid
flowchart LR
  A[Employee clicks Apply] --> B[Apply platform reads profile and consent from SF]
  B -- ready --> C[Apply form]
  B -- missing --> D[SSO to SF Careers: accept DPCS]
  D -- return to same job and apply --> E
  C --> E[Submit application]
  E --> F[SF RCM application]
```

The return path is a design requirement still to be proven with the apply platform.

## 3. Option analysis

A, B and C score within 0.15 of each other, so the gates decide, not the score. Scores are architectural judgement (1 poor, 5 strong).

| Criterion | Weight | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- | --- |
| Employee experience | 25% | 5 | 3 | 3 | 4 | 4 |
| Privacy and compliance | 25% | 2 | 5 | 5 | 3 | 1 |
| Coverage and reliability | 20% | 4 | 5 | 2 | 1 | 2 |
| Effort (5 = low) | 10% | 5 | 3 | 5 | 3 | 2 |
| Maintainability | 10% | 5 | 3 | 4 | 2 | 1 |
| Time to value | 10% | 4 | 3 | 5 | 3 | 2 |
| **Weighted score** | 100% | **3.95** | **3.90** | **3.80** | **2.75** | **2.15** |

| Option | Strength | Weakness |
| --- | --- | --- |
| A Remove internal DPCS | No detour | Legal approval and profile creation unproven |
| B SSO redirect | Covers every applicant at point of need | Vendor build, one detour |
| C Campaign | Quick, no build | Non-responders still fail |
| D Consent by API | Consent inside apply flow | Needs an existing profile |
| E External candidate | Application can be created | Duplicates, wrong policies, poor reporting |

## 4. Solution design

### Option B: integration requirements

| ID | Requirement | Owner |
| --- | --- | --- |
| B1 | Identify the employee by SSO and map to the SF user ID | Platform vendor, IAM |
| B2 | Before the form, read the internal candidate by user ID, including the consent date | Platform vendor, HRIT |
| B3 | If missing, deep-link to SF Careers or My Candidate Profile | Platform vendor, HRIT |
| B4 | Preserve job ID and any entered data; offer a return link | Platform vendor |
| B5 | Re-check on return; allow retry if the profile is not yet visible | Platform vendor |
| B6 | Log blocked, redirected and completed attempts | Platform vendor |
| B7 | If the check itself fails, show a message and a manual route | Platform vendor |

SAP learning content says DPCS 2.0 [prompts internal candidates when they open My Candidate Profile or apply](https://learning.sap.com/courses/sap-successfactors-recruiting-recruiter-experience-administration/managing-candidate-profile_fae33a2e-f039-4a79-9e28-2ac1ea417c53). SAP also notes that [profiles can be missing from API results until found in Candidate Search](https://userapps.support.sap.com/sap/support/knowledge/en/3269371), so test B2 against this.

### Option A: configuration proof

1. Confirm Careers permissions for the test population.
2. In the Test tenant, remove the internal DPCS for one country; leave external unchanged.
3. Check an existing never-logged-in employee, a new hire and an employee who had accepted.
4. Check whether the Recruiting Daily Rules Processing batch job affects profile creation.
5. Raise an SAP case to confirm supported behaviour. An [older admin guide](https://docplayer.net/19726025-Successfactors-recruiting-management-administration-guide.html) suggests profiles exist without an internal statement; treat this as unverified.

### Option C: adoption

Campaign to all employees, a new-joiner onboarding task and a monthly report of employees without consent. Publishing a revised statement [requires candidates to accept again](https://userapps.support.sap.com/sap/support/knowledge/en/2763856).

## 5. Privacy, security and risks

- The integration user gets read access only to the candidate fields the pre-check needs.
- Profile lookups use the authenticated identity, never a typed email or ID.
- Consent evidence stays in SuccessFactors. Any API-written consent needs separate Legal approval.

| Risk | Rating | Mitigation | Owner |
| --- | --- | --- | --- |
| Employee abandons at redirect | Medium | Save state, return link, reminder | Platform vendor, TA |
| The apply platform cannot pre-check | High | Redirect on failure; escalate | Platform vendor |
| Profile not visible to API after consent | Medium | Retry and SAP case | HRIT |
| Country privacy rules differ | High | Country-by-country assessment | Privacy |
| Campaign non-response | High | Do not rely on C alone | HR |
| Release changes behaviour | Medium | Add to release regression tests | HRIT |

## 6. Delivery roadmap (SAP Activate)

| Phase | Work | Exit gate |
| --- | --- | --- |
| Discover | Measure failed applications and affected population | Problem agreed |
| Prepare | Name owners; engage Privacy and the apply platform | Team and access ready |
| Explore | Tenant proof for A; platform feasibility for B; start C | ADR-001 approved |
| Realize | Build B or configure A; update permissions | Tests passed |
| Deploy | Communications, support script, cutover and rollback | Go decision |
| Run | Monitor failures, drop-off and consent coverage | Targets reviewed monthly |

**Rollback:** switch off the platform pre-check, or republish the internal DPCS, and send employees to SF Careers.

### Test scenarios

| Scenario | Expected result |
| --- | --- |
| Never logged in to SF | Redirect, consent, return, apply succeeds |
| Already accepted | Apply with no detour |
| Declines DPCS | No application; clear message; privacy handling confirmed |
| Statement republished | Employee asked to accept again |
| New hire and rehire | One profile only |
| SF check unavailable | Message and manual route shown |

### Open questions

- [ ] Which API calls and error does the apply platform see?
- [ ] Can the apply platform pre-check, deep-link and resume?
- [ ] Which countries are in scope, and what does Privacy require?
- [ ] Does SAP support profile creation without internal DPCS?
- [ ] Who sits on the design authority and owns the decision?
