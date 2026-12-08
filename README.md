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

The key issue was not the theft itself. PHI had been exported to a local CSV file and stored on an endpoint device, increasing the impact of
# northwind-hipaa-breach-assessment-