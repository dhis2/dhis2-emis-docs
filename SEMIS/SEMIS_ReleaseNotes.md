# Release Note

SEMIS-2.1.0

Version 2.1.0 is a web app release for DHIS2 version 2.41, 2.42 and 2.43.

New Features:

## Core

1. The SEMIS version is shown at the bottom of the menu
2. Configuration pages are available only to administrators
3. Default profiles and profile configuration

## Components
1. Top header with breadcrumb navigation
2. Date picker with date range, academic year and selected date chip
3. New multi select, full width dropdown buttons and generic form fields built from the program configuration

## Functions
1. Program Rules now run on the DHIS2 Rule Engine, ensuring full functionality for all configurable program rules
2. Paging for tables and for all tracked entity requests

## Student Profile (new module)
1. Profile built from the program metadata, with summary, photo, details, tabs, academic year selector, edit and final decision (SEMIS-248)

## Enrollment
1. Clicking a row opens the learner profile
Support for sections

## Attendance
1. Mark present by default
2. Mark all as present
3. Attendance status tracking, data validation and alerts

## School Calendar

1. Management of terms, non school days and general details
Holiday popover and grid view

## Configurations

1. Student and staff profile configuration and dashboard cards
2. Attendance class configuration
3. The Android app settings are created when missing

## Transfer Execute

A transfer cannot be executed without a destination school, and learners with a pending transfer cannot be transferred again

## Improvements

### Core
1. Start-up configuration warnings say which settings to review and are shown only to administrators
2. English, French and Portuguese translations, including the School Calendar 

### Components
1. Empty template: the IDs are reserved at download, at most 1000 rows per file, and no file is downloaded without IDs
2. Bulk export: Attendance file with the list columns, a class record status row and the reason of absence
3. Bulk export: Performance and Final result files with the list columns; the final result file is imported as "Assign final result" 
4. Bulk export: each stage is read once per class and whole option codes are kept in the lists 
5. Bulk export: the enrollment date column has the program label 
6. Bulk import: the file is checked before saving (options, value types, enrollment date, repeated values and staff duplicates), and the class is filled in the empty template
7. Bulk import: each row that fails the check shows its reason
8. Bulk import: stats of each run, only valid rows are sent, import is blocked after a failed dry run and the summary title matches the step
9. Academic years are listed in chronological order in the header

### Functions
1. Requests use the tracker parameter names of DHIS2 2.41 and later 
2. Unique values in a file are checked in batches of up to 100 per request 

### Enrollment

1. Messages when a delete succeeds or fails; the form is filled from the header filters
Search parameters are kept when opening the profile

### Attendance
1. Take attendance adds only the status and reason columns
2. The attendance calendar uses the selected academic year
### Performance
1. The Performance file is checked by the configured terms
2. Edit mode label and refresh after import
### Final Result
1. The promotion summary shows only the current promotion (SEMIS-202)
2. The list goes back to page 1 when a filter changes
### School Calendar
1. Clearer academic year cards on the home page (SEMIS-285)
Back button and loading placeholders
### Transfer
1. The list shows the origin school of the request and the request time, with the status as the last column
### Transfer Execute
The destination school is always required and can be searched (SEMIS-245)