# Acceptance Criteria

Acceptance criteria define the conditions that must be satisfied for a user story to be accepted.

## US-1: Student Registration
- **Given** the student is on the registration page.
- **When** the student enters valid details and submits the form.
- **Then** a new student account should be created.
- **And** a registration confirmation should be displayed.

## US-2: Student Login
- **Given** the student has a registered account.
- **When** correct login credentials are entered.
- **Then** the student should be logged in successfully.
- **And** redirected to the dashboard.

## US-3: View Events
- **Given** the student is logged in.
- **When** the student opens the events page.
- **Then** a list of upcoming events should be displayed.

## US-4: Event Registration
- **Given** the student is logged in and an event is open for registration.
- **When** the student clicks the Register button.
- **Then** the participation request should be recorded.
- **And** a confirmation message should be displayed.

## US-5: Add Events
- **Given** the admin is logged in.
- **When** the admin submits valid event details.
- **Then** the new event should be added to the system.

## US-6: Approve Participation
- **Given** a student has registered for an event.
- **When** the admin approves the participation request.
- **Then** the student status should change to Approved.

## US-7: View Participation Reports
- **Given** the faculty coordinator is logged in.
- **When** the coordinator opens the reports section.
- **Then** participation reports should be displayed.

## US-8: Manage Student Records
- **Given** the admin is logged in.
- **When** the admin updates student information.
- **Then** the updated student details should be saved successfully.

## Conclusion
The acceptance criteria make each user story clear, measurable and testable.
