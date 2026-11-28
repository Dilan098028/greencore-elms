# ELMS - Enterprise Laboratory Management System

## Project Overview

**Organization:** GreenCore Manufacturing (Pvt) Ltd.  
**System:** Enterprise Laboratory Management System (ELMS)  
**Platform:** Python / Google Colab / SQLite / Google Drive  
**Database:** elms_database.db  
**Documentation date:** 2026-11-27 18:23 UTC

## 1. Project Purpose

ELMS is a laboratory management system prototype designed to demonstrate
sample management, laboratory testing, results review, quality oversight,
equipment records, inventory control, document control and audit logging.

It is a demonstration and development prototype. It is not a certified
or accredited laboratory information management system.

## 2. Main Functional Modules

1. Company configuration and user management
2. Role-based access control
3. Customer and product registration
4. Sample registration and tracking
5. Test method management
6. Specification management
7. Test assignment
8. Laboratory result entry
9. Independent result review
10. Nonconformity management
11. Corrective and preventive action management
12. Equipment registration and calibration records
13. Chemical inventory and stock transactions
14. Document control and revision history
15. Audit logging
16. Quality authorization workflow
17. Certificate of Analysis demonstration generation
18. Management dashboard and reporting

## 3. User Roles

- ADMIN
- LAB_MANAGER
- QUALITY_MANAGER
- ANALYST
- REVIEWER
- INVENTORY_OFFICER

Access is controlled through the configured ROLE_PERMISSIONS mapping.
The session-aware permission helper checks an explicitly supplied session.
The reviewer workflow has been updated to use explicit reviewer identity
and reviewer-specific audit attribution.

## 4. Data Workflow

Sample registration
-> Test assignment
-> Laboratory result entry
-> Independent result review
-> Quality authorization
-> Demonstration COA generation

Each stage is represented by database records and configured workflow rules.
The final validation report records which database checks were performed.

## 5. Database

The system uses SQLite with relational tables and foreign-key relationships.
The database is stored in Google Drive.

Database checks performed in this validation:
- SQLite integrity check
- Foreign-key consistency
- Required table availability
- Workflow relationship checks
- Result/specification consistency where schema permits
- Audit log required-field checks
- Audit protection trigger inspection

## 6. Audit Trail

Audit records include user ID, action, table name, record ID, old value,
new value and timestamp.

The current prototype uses SQLite triggers to prevent ordinary UPDATE
and DELETE operations on audit logs where configured.

These controls do not provide cryptographic tamper evidence or protect
against a privileged person modifying the database file directly.

## 7. Standards Context

The prototype was designed with selected concepts from:
- ISO 9001:2015 Quality Management Systems
- ISO/IEC 17025:2017 Competence of Testing and Calibration Laboratories

Potentially relevant concepts include documented information, competence
and authorization roles, traceability, equipment records, result review,
nonconformity handling, corrective action and record integrity.

This project has NOT been independently assessed for full conformity.
It does NOT establish ISO certification or laboratory accreditation.
Actual conformity requires controlled procedures, validated methods,
competence evidence, traceability, impartiality controls, risk-based
management, technical records and an independent assessment.

## 8. Demonstration Data Warning

Existing sample, result, calibration, inventory, nonconformity, CAPA and
review records may contain synthetic or demonstration information.

Demonstration records must not be represented as real customer results,
validated measurements, actual calibration certificates or genuine
quality approvals.

The example specification values are not established legal or commercial
product specifications.

## 9. Known Technical Limitations

- Google Colab is a development and demonstration environment.
- SQLite is not configured here as a multi-user production database.
- Concurrent users and concurrent database writes require stronger
  database and application architecture.
- Runtime restarts require reconnection and reinitialization of functions
  and user sessions.
- Session identity is not yet a substitute for a complete production
  authentication and authorization architecture.
- Remaining global current_user dependencies must be reviewed.
- The data_basis value used by quality authorization is manually asserted
  and is not independently verified by the system.
- Audit triggers do not provide cryptographic tamper evidence.
- PDF structural validation does not necessarily prove every displayed
  field is correct.
- Backup recovery and disaster-recovery procedures require operational
  testing.

## 10. Recommended Production Improvements

1. Deploy a server-based application with managed authentication.
2. Use a production relational database with concurrency support.
3. Bind every operation and audit event to a verified authenticated user.
4. Enforce permissions server-side for every business operation.
5. Implement controlled document approval and electronic signatures.
6. Implement validated methods, equipment traceability and reference
   standards management.
7. Establish backup, restore, retention and disaster-recovery procedures.
8. Conduct formal software validation and user acceptance testing.
9. Establish laboratory SOPs, training and competency records.
10. Perform an independent ISO/IEC 17025 gap assessment before any
    accreditation claim.

## 11. Final Validation Snapshot

- Tests passed: 13
- Tests failed: 1
- Warnings: 2
- Database tables: 24
- Active users: 4
- Audit records: 37

See the accompanying final validation report for detailed results.

## 12. Completion Statement

This document describes a laboratory management system prototype.
Completion of software development does not mean production readiness,
regulatory approval, ISO certification or laboratory accreditation.