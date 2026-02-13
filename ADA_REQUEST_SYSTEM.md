# ADA Request System

A deterministic process model for ADA accommodation requests.

## 1) Procedure (sequence only)

1. Person experiences access barrier.
2. ADA request submitted.
3. Intake recorded and time-stamped.
4. Review window opens.
5. Decision issued **or** deadline missed.
6. Outcome recorded.
7. Archive + audit trail preserved.

---

## 2) Procedure breakdown with rules

## Intake Stage

**Required input fields**
- Name
- Location
- Accommodation requested
- Date
- Supporting documents

**Rules**
- If any required field is missing → `REJECT_SUBMISSION`.
- If accepted → assign immutable `request_id`.
- If accepted → assign immutable `submitted_at` timestamp.

**System guarantees**
- Prevents disputes about whether submission existed.
- Establishes jurisdiction and clock start.
- Creates immutable proof of intake.

## Review Stage

**Flow**
- Request ID exists.
- Responsible entity assigned.
- Review timer starts.

**Rules**
- Response deadline = **10 calendar days** from `submitted_at`.
- If response submitted on/before day 10 → proceed to decision validation.
- If no response by day 10 → `FLAG_NO_RESPONSE` + escalation trigger.

## Decision Stage

**Allowed decision types**
- `APPROVED`
- `DENIED`
- `PENDING`

**Rules**
- If `APPROVED` → `implementation_date` is required.
- If `DENIED` → `written_justification` is required.
- If `DENIED` and justification missing → `INVALID_DECISION` + escalation trigger.
- If `PENDING` → both `pending_reason` and `new_target_date` are required.

**Constraint**
- No silent denial.
- No free-text bypass of decision typing.

## Escalation Stage

Escalation is triggered when:
- No response by deadline.
- Denial lacks required justification.
- Repeated delays are detected.

Escalation is a visibility/accountability mechanism, not punishment.

---

## 3) Outcomes (closed set)

## OUTCOME_A_APPROVED
- `date_approved`
- `accommodation_details`
- `implementation_date`
- `responsible_party`

## OUTCOME_B_DENIED_VALID
- `written_justification`
- `legal_basis_cited`
- `date_issued`

## OUTCOME_C_DENIED_INVALID
- `missing_justification = true`
- `escalation_logged = true`

## OUTCOME_D_NO_RESPONSE
- `deadline_missed = true`
- `escalation_logged = true`

**Important:** “Nothing happened” is not a valid system outcome.

---

## 4) Records & memory layer (immutable audit)

For every request, preserve:
- Original submission
- All timestamps
- All responses
- All flags
- All escalations
- Final status

**Record rules**
- No overwrite operations.
- No silent edits.
- Every change is append-only in the audit trail.

---

## 5) Core execution model

The enforcement logic is exclusively rule-based:
- If X happens → do Y.
- If Y is missing → do Z.
- If time exceeds threshold → flag.

The system does not perform moral/legal balancing. Humans do.

The system guarantees process continuity and institutional memory.

---

## 6) Canonical pseudocode

```text
on_submit(request):
  require_fields(name, location, accommodation_requested, date, supporting_documents)
  request_id = create_request_id()
  submitted_at = now_immutable()
  status = IN_REVIEW
  assign_responsible_entity(request_id)
  start_timer(request_id, 10 days)

on_deadline_check(request_id):
  if no_response(request_id) and now > submitted_at + 10 days:
    flag(request_id, NO_RESPONSE)
    escalate(request_id, DEADLINE_MISSED)
    set_outcome(request_id, OUTCOME_D_NO_RESPONSE)

on_decision(request_id, decision):
  assert decision.type in [APPROVED, DENIED, PENDING]

  if decision.type == APPROVED:
    require(decision.implementation_date)
    set_outcome(request_id, OUTCOME_A_APPROVED)

  if decision.type == DENIED:
    if missing(decision.written_justification):
      invalidate(decision)
      escalate(request_id, DENIAL_WITHOUT_JUSTIFICATION)
      set_outcome(request_id, OUTCOME_C_DENIED_INVALID)
    else:
      require(decision.legal_basis_cited)
      set_outcome(request_id, OUTCOME_B_DENIED_VALID)

  if decision.type == PENDING:
    require(decision.pending_reason, decision.new_target_date)
    keep_in_review(request_id)
```
