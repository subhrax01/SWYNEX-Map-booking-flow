# SWYNEX | Field Service Booking Flow

A Flutter-based internship task repository documenting a **Field Service Booking** workflow, booking status lifecycle, sample records, and a validation checklist.

> **Internship:** SWYNEX App Development Internship  
> **Task:** Task 01 — Map Booking Flow  
> **Repository status:** Workflow documentation and sample validation data

## Project Overview

This repository captures how a field-service booking moves through its lifecycle. It includes a booking state-flow reference, a synthetic CSV dataset for practice, a field dictionary, and a reusable validation template.

The repository currently contains the task documentation and supporting data files. It should not be treated as a completed, runnable booking application yet.

## Booking Lifecycle

The booking statuses represented in this task are:

| Status | Meaning |
| --- | --- |
| `pending` | Booking has been created and is awaiting further action. |
| `open` | Booking is active and being handled. |
| `closed` | Booking has been completed or closed. |
| `cancelled` | Booking has been cancelled. |

### High-level flow

```mermaid
flowchart TD
    A([Booking created]) --> B[pending]
    B --> C[open]
    B --> D[cancelled]
    C --> E[closed]
    C --> D
```

This is a high-level workflow map for the task. Exact transition permissions and business rules should be confirmed against the internship specification before implementation.

## Repository Contents

| File | Purpose |
| --- | --- |
| `Code_Generated_Image.png` | Visual reference included with the task |
| `practice-data.csv` | Synthetic booking records for testing and analysis |
| `data-dictionary.csv` | Field names, examples, and meanings |
| `validation-template.csv` | Checklist template for recording test outcomes |
| `pubspec.yaml` | Flutter project configuration |
| `analysis_options.yaml` | Dart static-analysis/lint configuration |

## Booking Data Format

The sample CSV uses the following columns:

```csv
booking_id,service,slot,status,technician
BOOKING-0001,Installation,09:00,pending,Tech-B
```

| Field | Description |
| --- | --- |
| `booking_id` | Unique booking identifier; preserve as text |
| `service` | Service type, such as Installation, Repair, or Consultation |
| `slot` | Scheduled time slot in 24-hour format |
| `status` | Current booking lifecycle state |
| `technician` | Assigned technician identifier |

All records in `practice-data.csv` are synthetic practice data, not real customer or technician information.

## Validation Checklist

The `validation-template.csv` file provides a starting point for recording test evidence.

| Test ID | Test case | What to verify |
| --- | --- | --- |
| T01 | Normal input | A complete booking record is accepted and its fields are represented correctly. |
| T02 | Missing or empty input | Required fields are identified when absent or blank. |
| T03 | Constraint violation | Invalid status, slot, or other out-of-range values are flagged according to the agreed rules. |

Fill in the `observed`, `pass_fail`, and `evidence` columns only after actually running the relevant checks. Do not mark a test as passed without evidence.

## Flutter Project Setup

This repository includes a Flutter project configuration. To check the local Flutter environment and resolve dependencies:

```bash
flutter doctor
flutter pub get
```

A runnable application entry point and UI implementation are not currently included in the repository.

## Possible Next Implementation Steps

1. Confirm the allowed status transitions and required booking fields from the task brief.
2. Implement a booking model and input validation.
3. Build the booking-flow interface in Flutter.
4. Add tests for valid, missing, and invalid booking data.
5. Record actual test results in `validation-template.csv`.

## Author

**Subhranil Paul**  
[GitHub Profile](https://github.com/subhrax01)

---

*Prepared as supporting documentation for the SWYNEX App Development Internship task.*
