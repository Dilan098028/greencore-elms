# ELMS Final Validation Report

**Validation date:** 2026-11-27 18:23 UTC

## Summary

- PASS: 13
- FAIL: 1
- WARN: 2
- Database tables: 24
- Audit records: 37

## Detailed Test Results

| Category | Test | Status | Details |
|---|---|---|---|
| 25.4 | Legacy permission dependency inspection | WARN | 1 function(s) still use legacy has_permission |
| 25.4 | Global session dependency inspection | WARN | 13 function(s) reference current_user |
| 25.5 | Six required roles configured | PASS | Configured: 6; Required: 6 |
| 25.5 | RBAC permission matrix | PASS | 48 checks; 0 failures |
| 25.5 | Invalid and inactive session rejection | FAIL | 3/4 rejected |
| 25.5 | Available real session identity checks | PASS | 2 sessions available; 0 invalid |
| 25.6 | Core workflow table availability | PASS | Missing: [] |
| 25.6 | Workflow relational integrity | PASS | Orphan records: 0 |
| 25.6 | Review reviewer identity references | PASS | Invalid reviewer references: 0 |
| 25.6 | Result/specification status consistency | PASS | Inconsistent results: 0 |
| 25.7 | SQLite database integrity | PASS | ok |
| 25.7 | Foreign key integrity | PASS | Violations: 0 |
| 25.7 | Required database table availability | PASS | 22/22 present |
| 25.7 | Audit log required field integrity | PASS | Missing required values: 0 |
| 25.7 | Audit update/delete protection triggers | PASS | Missing: [] |
| 25.7 | Database role configuration | PASS | Missing: [] |

## Database Table Inventory

- `audit_logs` — 37 records
- `calibrations` — 1 records
- `capa_actions` — 3 records
- `chemical_transactions` — 3 records
- `chemicals` — 1 records
- `coa_register` — 0 records
- `customers` — 1 records
- `departments` — 5 records
- `document_history` — 3 records
- `documents` — 1 records
- `equipment` — 1 records
- `nonconformities` — 1 records
- `products` — 1 records
- `quality_authorizations` — 0 records
- `result_reviews` — 1 records
- `results` — 2 records
- `roles` — 6 records
- `sample_events` — 3 records
- `samples` — 1 records
- `specifications` — 1 records
- `test_methods` — 4 records
- `test_requests` — 1 records
- `user_roles` — 4 records
- `users` — 4 records

## Additional / Unidentified Tables

- `departments`
- `sample_events`

## Legacy Permission Dependencies

- `has_permission()`

## Global Session Dependencies

- `approve_document()`
- `assign_test()`
- `authenticate_user()`
- `authorize_equipment_release()`
- `has_document_authority()`
- `has_permission()`
- `log_audit()`
- `process_chemical_transaction()`
- `process_inventory_transaction()`
- `record_document_history()`
- `register_sample()`
- `update_employee_role()`
- `update_employee_status()`

## Important Interpretation

Warnings identify items requiring human review. A PASS means only that the specific automated check passed. This report does not establish ISO certification, accreditation or production readiness.

No application workflow records were intentionally created, updated or deleted by this validation module.