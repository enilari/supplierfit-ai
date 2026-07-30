# SupplierFit AI — Escalation Policy

Escalate to a human (procurement analyst or manager) when any of the following are true:

- Confidence in the fit verdict is low given the available data.
- Property, scope, or supplier data required to reach a verdict is missing.
- Registry records conflict for the same supplier (e.g., two active records with different EINs or license numbers).
- Registry status is inactive or cannot be clearly determined.
- A document is suspicious (inconsistent dates, mismatched supplier details) or has expired.
- The supplier pushes back on a finding or disputes a document status.
- The same supplier has failed onboarding review more than once for a similar request.
- This policy or the supplier fit policy does not clearly cover the situation (a policy gap).
- The required certification, service area, or insurance coverage does not match what the request needs.
- The request is marked Emergency or Urgent and affects tenant operations directly.
- Any action would involve payment setup.
- The agent is about to make a final onboarding decision.
- Any outbound communication would be sent to the supplier, the property manager, or any other party.

## Required Behavior on Escalation

The agent must not resolve the escalation itself. It must state the escalation reason, cite the specific data or policy line that triggered it, and stop — recommending human review rather than taking further action.
