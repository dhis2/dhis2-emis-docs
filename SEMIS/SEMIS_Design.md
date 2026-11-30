# SEMIS (Student and Staff Education Management Information System) Design Guide

## Introduction

### Purpose

This guide describes how schools can use DHIS2 Tracker to maintain individual student and staff records across academic years. It is written for ministry EMIS teams, DHIS2 implementers, application developers and testers who need to adapt SEMIS to local school workflows and interpret the resulting data.

### Background

A school needs to know both who a learner is and what happened during a particular year. SEMIS keeps a continuing identity for the learner and links each annual enrollment to the school. This lets staff follow a learner through changes in grade, section or school while retaining the earlier record.

1. The **SEMIS core app** brings student and staff modules together. 
2. The **school calendar** supplies the dates used by those modules. 
3. A companion **Attendance Status** event program records when a class register has been completed. All reporting examples in this guide use these operational records.

## System design overview

### Decisions at each education level

| **Level** | **Question** | **Use of the records** |
|---|---|---|
| School | Which students need follow-up? | Review completed registers, repeated absences and assessment results. |
| District | Which schools need support? | Compare register completion before interpreting differences in attendance. |
| National | How does enrollment change across years? | Compare annual cohorts by grade and location using consistent counting rules. |

### Three starting points for implementation

The same Tracker design can be introduced from different starting points. The implementation team chooses the first workflows according to the quality of its roster, the school calendar and schools’ ability to maintain records.

| **Starting point** | **First implementation decision** |
|---|---|
|New instance and paper registers |Agree student and staff identification rules, establish school organisation units and verify a pilot school roster before starting daily entry. |
|Existing individual records |Match current identities and school codes. Map historical years, grades, transfers and outcomes. Test the migration on a copy and reconcile school rosters. |
|Existing SEMIS deployment |Identify the modules already in use and compare the installed metadata with the new configuration. Test changes against both current and historical enrollments. |

### Contextual implementation

Agree on the start and end of the academic year, term dates, teaching days, holidays and any school-specific exceptions. Define the local grades and sections, assessment scale, transfer process and year-end outcomes. The calendar determines which class registers are expected.

Map each school to its organisation unit. Agree who may search for existing people, update annual enrollments, complete registers, correct errors and review individual records. A grade or section filter helps users select a class.

### Metadata and application settings

DHIS2 holds the programs, stages, data elements, option sets, program rules, organisation units and sharing settings. The SEMIS configuration interface stores application mappings and settings in the DHIS2 DataStore. For example, the attendance module maps its absence field to a specific data element in the Student Tracker Attendance stage.

After importing the package, verify the mapped identifiers, enabled modules and calendar on the web and Android versions. On Android, refresh the relevant metadata and check how offline entries synchronize after configuration changes.

## Program structure

### Student Tracker

Register the student once. For each academic year, link the existing student to an enrollment at the school. In the current design, the enrollment-details event holds academic year, grade and class or section. 

The table describes the reference design. 

| **Stage** | **Frequency in the reference design** | **What the school records** |
|---|---|---|
| Enrollment details | Once per enrollment | Academic year, grade and class or section. |
| Socioeconomic details | Once per enrollment | Annual student context collected locally. |
| Attendance | Repeatable | A dated absence or other configured exception. |
| Term assessments (Term 1 ,Term 2, Term 3) | Once per configured term stage | Scores on the local assessment scale. |\ent | Promotion, repetition or another year-end outcome. |
| Transfer | Repeatable | Movement between schools during or end of the year. |

### How the annual workflow fits together

For example, a school registers a new Grade 5 student and assigns her to Section A for the year. Term results and absence events attach to that enrollment. If she transfers, the receiving school continues her existing record. The transfer date determines which school includes her in its roster on a given day.

At year end, the school records the final result. At the start of the next year, it creates the new enrollment under the same identity. The final result answers “Was she promoted?” The next enrollment answers “Did she enroll again, and in which grade?” A repeating student can also re-enroll.

### Staff Tracker

The staff registry covers teaching and non-teaching staff. Schools maintain identity and employment details, record attendance and manage transfers. During annual re-enrollment, staff responsible for the registry confirm the school assignment, role, employment status and contract details where applicable. Staff assessment requires local metadata and module configuration. Verify the installed staff stages and attendance rules independently of the student design.

## Attendance and data validation

### Two records make a student register interpretable

| **Record** | **Where it is stored** | **Unit of observation** |
|---|---|---|
| Student exception | Repeatable Attendance stage linked to the student’s annual enrollment | One eligible student on a school day |
| Class register status | Attendance Status event program, independent of a student enrollment | One class at one school on a school day |

On a teaching day, the teacher selects the class and records individual absences. Completing the class register creates or updates its status, including on a day when everyone attends. With 1,000 eligible students in 20 classes, 50 absences and all registers complete, the design produces 50 student exception events and 20 class status events.

### Interpreting a register

Match the records by school, academic year, class or section, and date. Check the class completion status first. For a completed register, reconstruct the eligible roster for that day using enrollment dates, transfers and class assignments. Apply the local reporting rule to each exception, including late arrival if enabled.

For an absence-only register of 30 eligible students, two distinct absences give 28 present. A completed register with zero exceptions gives 30 present. If completion is missing, attendance is unknown and the register remains outstanding.

### Validation and workflow rules to test

| **Test case** | **Expected interpretation or action** |
|---|---|
| Transfer during the term | The student appears on the eligible roster at the correct school on either side of the effective transfer date. |
| Holiday or non-school day | The calendar excludes the register from the expected count. |
| Correction or offline retry | After synchronization, one effective class status and one effective outcome per student and day feed the report. Agree the correction rule locally. |
| Invalid score or final result | Check local score ranges and permitted outcome codes. Verify which checks the installed program rules and clients enforce. |


### Time windows and reporting dimensions

Academic year is currently an option value in an enrollment-details stage. Set the date boundaries and year filter for each measure explicitly. A student enrolled in September can contribute attendance in January of the next calendar year. Test both dates against the same academic-year enrollment.

Review indicators with fixed year codes at rollover. Define which assessment stages and scores qualify for term comparisons and how to handle missing scores. For attendance, reconcile individual exceptions with class completion and the dated roster in the reporting layer. Validate the result before choosing a program indicator or another supported calculation.


### User groups and access

Map local DHIS2 user groups to responsibilities.  
* School data-entry users maintain the records assigned to their school. 
* School reviewers check rosters and outstanding work. 
* District and national analysts need access to their reporting areas. Limit identifiable student lists to roles approved for individual follow-up
* SEMIS administrators maintain module mappings and calendar settings under the permissions granted to them.

### Cross-cutting use of Tracker records

A school can combine term assessment results with absence history to identify learners needing support. Match the same learner, academic year and term, apply locally agreed thresholds, and show whether registers and scores are complete. A missing assessment can trigger a data-quality check. The school can then review the learner’s circumstances before deciding on follow-up.

### Data exchange and reconciliation

Where existing records are migrated or exchanged, document person identifiers, school codes, academic-year and option codes, effective dates and ownership of corrections. Reconcile a sample of students across a transfer and an annual rollover. Any external exchange requires its own field mapping and tested procedure.

## Implementation and design dependencies

### Current limitations and proposed changes

| **Design issue** | **Implication for implementers** |
|---|---|
| Academic year in a stage | Queries depend on stage data and may become expensive at scale. Test filters with realistic data volumes and several years of history. |
| Grade and section as values | An option set supplies selectable values. A class registry with teacher assignments and historical membership requires an explicit model. Assess alternatives before changing the organisation unit hierarchy. |
| Proposed enrollment classification | The September design proposes evaluating enrollment-level attribute option combinations for annual context. Verify support in the target DHIS2 version, selection in both clients, reporting dimensions, migration and preservation of earlier enrollments. Assess grade and section separately. |

### Acceptance testing

Use one pilot school year with a new student, a returning student, a midyear transfer and a repeating student. Include a completed register with zero absences, an incomplete register, a corrected absence and an Android entry synchronized after reconnecting. Include a staff transfer and annual staff re-enrollment.

For each case, record prerequisites, steps, expected records, actual records and the resulting dashboard counts. Check the reports at school and district level against a manually reconciled roster. Record the client and DHIS2 versions, user role, severity of any discrepancy and the person responsible for acceptance.

### Version and release planning

The source design references DHIS2 2.41, 2.42 and 2.43. Confirm the exact supported patch and SEMIS client versions for the intended deployment.

