# Northwind Health – HIPAA Breach Assessment

## Challenge Overview

Northwind Health is a healthcare SaaS provider supporting approximately 400 clinics and acting as a HIPAA Business Associate.

The objective of this exercise was to assess four privacy incidents using the HIPAA Breach Notification Rule, determine whether they were reportable breaches, identify notification requirements, analyse root causes, and provide recommendations for management and affected clinics.

---

# Executive Summary

| Incident | Decision |
|-----------|-----------|
| A – Stolen Laptop | Not Reportable |
| B – Wrong Clinic | Not Reportable |
| C – Ex-Partner Access | Reportable Breach |
| D – Public Report Links | More Facts Required (Treat as Likely Reportable) |

While Incidents A and B are not reportable HIPAA breaches, I would still notify the affected clinics under Northwind's contractual requirement to notify suspected breaches within five business days.

---

# Incident A – Stolen Laptop

## Assessment

**Decision: Not Reportable**

The laptop contained PHI, however full-disk encryption was enabled, the device was locked, and a remote wipe was issued. Under HIPAA, encrypted PHI is considered secured information. Based on the available facts, there is no evidence that encryption keys were compromised, so the incident would not meet the threshold for a reportable breach.

## Root Cause

The key issue was not the theft itself. PHI had been exported to a local CSV file and stored on an endpoint device, increasing the impact of device loss.

## Recommended Actions

- Review the business need for local PHI exports.
- Restrict local storage of patient data where possible.
- Continue enforcing encryption across all corporate devices.

## Notification Requirements

Although not reportable under HIPAA, I would notify Lakeside Clinic within five business days under the contractual requirement to report suspected privacy incidents.

---

# Incident B – Wrong Clinic

## Assessment

**Decision: Not Reportable**

A spreadsheet containing PHI was emailed to the wrong clinic. The recipient identified the error, confirmed deletion within an hour, and provided written confirmation that no copy was retained.

Considering the nature of the recipient, the limited exposure, the confirmation of deletion, and the available mitigation, there is a low probability that the PHI was compromised.

## Root Cause

Insufficient controls were in place to verify recipients before transmitting patient data externally.

## Recommended Actions

- Implement DLP controls for PHI.
- Introduce recipient verification prompts.
- Require additional validation when sending patient information externally.

## Notification Requirements

I would notify Lakeside Clinic within five business days as patient information was disclosed outside the intended recipient group, even though the final determination is non-reportable.

---

# Incident C – Ex-Partner Access

## Assessment

**Decision: Reportable Breach**

A support engineer accessed a patient's record six times over three weeks without a support ticket or documented business need.

The workforce exception does not apply because the access was unrelated to legitimate job responsibilities. The PHI was intentionally viewed by an individual without an authorised purpose and there is no effective mitigation available after the fact.

## Root Cause

Excessive access privileges combined with insufficient monitoring of inappropriate access to patient records.

## Additional Risk

This incident presents both a privacy risk and a potential personal safety risk. Because the individual accessed the records of a former partner, there is a risk that information could be used for unwanted contact, harassment, or stalking.

## Recommended Actions

- Implement monitoring for unusual access behaviour.
- Alert when records are accessed without a related ticket or business justification.
- Conduct periodic audits of employee access to patient information.
- Review role-based access controls.

## Notification Requirements

The affected clinic should be notified no later than **14 December 2026**.

As the Covered Entity, the clinic would then determine any patient notification requirements.

---

# Incident D – Public Report Links

## Assessment

**Decision: More Facts Required (Treat as Likely Reportable)**

A sharing feature allowed reports to be accessed without authentication.

For 13 links there is no evidence of unauthorised access. However, 4 links affecting 412 patients were accessed from unknown IP addresses, including search engine crawlers.

At this stage there is insufficient evidence to demonstrate a low probability of compromise. Until additional investigation is completed, the incident should be managed as a likely reportable breach.

## Root Cause

Privacy and security requirements were not adequately incorporated into the design, testing, and release of the report-sharing feature.

## Recommended Actions

- Require authentication for all shared reports.
- Introduce privacy review into the SDLC process.
- Conduct security testing before deploying externally accessible features.
- Review recently released functionality for similar exposures.

## Notification Requirements

The affected clinics should be notified no later than **11 December 2026** while the investigation continues.

---

# Notification Summary

| Incident | HIPAA Outcome | Clinic Notification | Deadline |
|-----------|-----------|-----------|-----------|
| A | Not Reportable | Yes (Contractual Requirement) | 10 Dec 2026 |
| B | Not Reportable | Yes (Contractual Requirement) | 11 Dec 2026 |
| C | Reportable Breach | Yes | 14 Dec 2026 |
| D | Likely Reportable | Yes | 11 Dec 2026 |

Northwind is acting as the Business Associate and is therefore responsible for notifying the affected clinics.

The clinics, as Covered Entities, are responsible for notifying patients where required.

---

# Deliverable 4 – Clinic Notice (Incident D)

**Subject: Privacy Incident Notification – Report Sharing Feature**

Dear Privacy Officer,

We are notifying you of a privacy incident affecting reports associated with your clinic.

Between 26 November and 5 December 2026, a newly introduced report-sharing feature generated links that could be accessed without authentication. The affected reports contained patient information included in operational reporting.

Upon discovery, Northwind immediately disabled the feature, preserved relevant logs, and launched a forensic investigation. Current evidence indicates that some links were accessed from external IP addresses that have not yet been attributed to authorised users.

We ask that your organisation preserve any records relating to shared reports while the investigation continues. We will provide further updates as additional findings become available and will support any notification decisions if required.

Please contact the Northwind Privacy Office with any questions regarding this matter.

Kind Regards,

**Northwind Privacy Office**

---

# Deliverable 5 – CEO Brief

Incident C is a reportable HIPAA breach resulting from unauthorised employee access to patient information.

Incident D should currently be treated as a likely reportable breach until the investigation demonstrates otherwise.

Incidents A and B do not meet the threshold for HIPAA breach reporting due to encryption protections and mitigating evidence, but both should still be disclosed to the affected clinics under contractual obligations.

The key decision required is whether to issue precautionary notifications for Incident D immediately or wait for final forensic findings. I recommend notifying now due to the five-business-day contractual requirement.

---

# Key Lessons Learned

1. Encryption remains one of the most effective safeguards against breach notification obligations.
2. Contractual notification requirements may be stricter than regulatory reporting obligations.
3. Insider threats can create both privacy and personal safety concerns.
4. Privacy-by-design controls should be integrated into all software development and change management processes.
5. Organisations should implement monitoring capable of detecting inappropriate access to sensitive records.
6. Technical controls should support employees handling PHI rather than relying solely on user judgement.

---

# Disclaimer

Northwind Health, its employees, clinics, systems, and all incidents referenced in this report are fictional and were created for training purposes as part of a 

Northwind Health – HIPAA Breach Assessment

## Challenge Overview

Northwind Health is a healthcare SaaS provider supporting approximately 400 clinics and acting as a HIPAA Business Associate.

The objective of this exercise was to assess four privacy incidents using the HIPAA Breach Notification Rule, determine whether they were reportable breaches, identify notification requirements, analyse root causes, and provide recommendations for management and affected clinics.

---

# Executive Summary

| Incident | Decision |
|-----------|-----------|
| A – Stolen Laptop | Not Reportable |
| B – Wrong Clinic | Not Reportable |
| C – Ex-Partner Access | Reportable Breach |
| D – Public Report Links | More Facts Required (Treat as Likely Reportable) |

While Incidents A and B are not reportable HIPAA breaches, I would still notify the affected clinics under Northwind's contractual requirement to notify suspected breaches within five business days.

---

# Incident A – Stolen Laptop

## Assessment

**Decision: Not Reportable**

The laptop contained PHI, however full-disk encryption was enabled, the device was locked, and a remote wipe was issued. Under HIPAA, encrypted PHI is considered secured information. Based on the available facts, there is no evidence that encryption keys were compromised, so the incident would not meet the threshold for a reportable breach.

## Root Cause

The key issue was not the theft itself. PHI had been exported to a local CSV file and stored on an endpoint device, increasing the impact of
# northwind-hipaa-breach-assessment-