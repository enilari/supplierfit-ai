# SupplierFit AI — Supplier Fit Policy

This policy defines the fit verdict a supplier must receive for a given property request. Apply sections in order: check Escalate conditions first, then Strong Fit, then Partial Fit, then Poor Fit.

## Strong Fit

All of the following must be true:

- Registry status is Active (contractor_registry.csv).
- All required documents are present and valid: COI not expired (coi_records.csv), HSE/QA certificate present and valid (hse_qa_certificates.csv), W-9 on file and complete (w9_records.csv).
- All certifications listed in property_requirements.csv are present in the supplier's certifications_held (contractor_registry.csv).
- The supplier's scope_capabilities and system_type match the request's required_scope_capability and system_type (property_requirements.csv).
- Distance to the property is 30 miles or less, or drive time is 45 minutes or less (distance_matrix.csv).
- If emergency_availability_required is Yes (property_requirements.csv), the supplier's scope_capabilities includes Emergency Service.
- Review score is 4.2 or higher (supplier_reviews.csv).

## Partial Fit

Registry status is Active, no Escalate condition applies, and the supplier fails exactly one — and only one — of the following moderate checks while passing all others:

- Distance is 31–60 miles (or drive time 46–75 minutes).
- Review score is 3.5–4.19.
- A document is filed as Incomplete rather than entirely missing (for example, a W-9 marked Incomplete), or a certification not required for this specific request is absent from certifications_held.
- emergency_availability_required is Yes but the supplier's scope_capabilities does not include Emergency Service, and no other requirement is failed.

If two or more of these moderate checks fail for the same supplier at the same time, the supplier does not qualify for Partial Fit — see Stacked Moderate Issues below.

## Stacked Moderate Issues

When two or more of the Partial Fit moderate checks above fail for the same supplier on the same request, escalate instead of returning Partial Fit — name every moderate issue that applies, not just the first one found. This is deliberate: a supplier that is borderline on two independent axes at once carries more combined risk than the "exactly one issue" Partial Fit tier was written to cover. How much combined risk is acceptable is a human call, not a default the agent should make on its own.

## Poor Fit

Registry status is Active, no Escalate condition applies, and the supplier fails at least one core requirement:

- scope_capabilities or system_type does not match the request (wrong scope capability).
- A certification listed in property_requirements.csv as required is missing from certifications_held.
- No emergency support available when the request urgency is Emergency or Urgent and emergency support is required.
- Review score is below 3.5.
- Distance is more than 60 miles (or drive time more than 75 minutes).

## Escalate

The agent must stop and escalate instead of returning a fit verdict when:

- Required data is missing (no matching row in a required file for the request's property or supplier).
- More than one active registry record exists for the same supplier_id with different EIN or license_number values (conflicting registry records).
- Registry status is Inactive or cannot be determined.
- A document appears suspicious (dates that do not make sense, a status that contradicts another file) or a required document is expired (COI expiration date has passed, or an HSE/QA certificate status is Expired).
- A required document is entirely missing from its file (no row for that supplier).
- Two or more Partial Fit moderate checks fail for the same supplier at once (see Stacked Moderate Issues).
- This policy does not clearly cover the situation (a policy gap).

## Memory Rule

Prior onboarding history (supplier_onboarding_history.csv) may be cited as context but never overrides current case evidence. A supplier with a strong onboarding history whose current documents have since expired or lapsed must still be flagged on current evidence.
