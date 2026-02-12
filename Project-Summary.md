# EasyQA — Project Summary

## Overview

EasyQA is a lightweight, manual-focused test management system designed to replace spreadsheet-based QA workflows for individual QA professionals or very small teams.

It is intended for cost-sensitive environments where no dedicated QA tooling is available and is meant to complement existing project management platforms (such as Jira), not replace them.

The system focuses exclusively on manual testing workflows and prioritizes simplicity, traceability, and pragmatic usability over enterprise features.

---

## Primary Objective

The primary goal of EasyQA is to replace complex spreadsheet-based QA processes with a structured, reusable, and traceable domain model that supports real daily QA work.

It is not intended to become an enterprise-grade product or automation platform.

---

## Target Users

- Individual QA analysts
    
- QA leads
    
- Small internal teams
    
- Freelancers working across multiple projects
    

The system is primarily single-user oriented, though it may tolerate occasional multi-user access. There is no authentication model in scope.

---

## Core Capabilities

### 1. Project Isolation

EasyQA supports multiple projects.  
Each project acts as an isolated workspace where test cases, cycles, executions, and bugs are scoped independently.

---

### 2. Test Case Management

Test cases represent reusable test specifications.

They:

- Belong to a single project.
    
- Define what should be tested.
    
- Have informational statuses (DRAFT, COMPLETE, DEPRECATED, etc.).
    
- Can be reused across multiple test cycles.
    

Test case status does not block execution but is used for filtering and reporting.

---

### 3. Test Cycle Management

A test cycle represents a testing campaign (e.g., sprint validation, feature validation).

When a cycle is created:

- The user selects test cases (typically filtered by feature or user story).
    
- Adding a test case to a cycle creates exactly one test execution linking that test case to that cycle.
    
- A test case cannot have multiple executions in the same cycle.
    

Test cycles are always editable. The end date is informational and used only for reporting.

---

### 4. Test Execution Tracking

Test executions represent the result of running a test case within a specific test cycle.

They:

- Are created when test cases are added to a cycle.
    
- Have a single status (PASS, FAIL, BLOCKED, NOT_EXECUTED).
    
- Can be updated over time.
    
- Represent the separation between test intent (test case) and test result (execution).
    

---

### 5. Lightweight Bug Tracking

EasyQA includes a minimal internal bug record system.

Important characteristics:

- Bugs exist primarily to preserve traceability between failed executions and defects.
    
- Formal defect tracking is expected to occur in external project management tools.
    
- Bugs can transition between OPEN and CLOSED.
    
- CLOSED bugs cannot be linked to new executions unless reopened.
    
- Bugs are not duplicated when reappearing; they are reopened.
    

There is no integration with external systems.

---

### 6. Reporting (Secondary Feature)

Reporting is intentionally simple and pragmatic.

Examples include:

- Number of failed tests per cycle
    
- Total bugs in project lifetime
    
- Last execution status per test case
    
- Basic cycle progress indicators
    

Reporting is not intended to provide advanced analytics or trend modeling.

---

## Lifecycle Policy

The system uses a mostly flexible lifecycle model:

- Test case status is informational.
    
- DRAFT and DEPRECATED test cases may still be added to cycles.
    
- Reports ignore DRAFT and DEPRECATED test cases by default (configurable).
    
- Test cycles remain editable at all times.
    
- Bugs enforce one rule: CLOSED bugs cannot be linked unless reopened.
    

There is no audit log or strict workflow enforcement.

---

## Non-Goals

EasyQA does not:

- Replace project management tools
    
- Manage backlog or sprints
    
- Integrate with CI/CD
    
- Import automated test results
    
- Provide authentication or role-based access control
    
- Provide audit history
    
- Replace enterprise defect tracking platforms
    

---

## Architectural Philosophy

- Clear separation of intent (test case) and result (test execution)
    
- Explicit traceability between execution and defect
    
- Project-level isolation
    
- Minimal enforcement
    
- Designed for pragmatic real-world QA usage