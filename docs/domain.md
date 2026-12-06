# Domain Specification

A personal to-do app: a user plans what they need to do on specific days (or within a time range), tracks it, and sees what they accomplished and what they failed.

This document describes **what** the domain is, in business terms. It does not describe technology (database, framework, HTTP). Code must use the terms defined here.

---

## 1. Ubiquitous language

| Term | Meaning |
|---|---|
| **User** | A person with an account. Owns tasks. |
| **Account status** | Whether a user's account is *Active* or *Deactivated*. |
| **Verification code** | A 6-digit code sent by email, used to prove the user owns an email address (registration, email change, password reset). |
| **Task** | One thing the user intends to do, with a title, optional description, a schedule and a status. |
| **Daily task** | A task to be done at any time during one specific calendar day. |
| **Range task** | A task to be done at any time between a start and an end moment (date + time). A range can be a couple of hours or several days. |
| **Recurring task** | A rule that automatically creates tasks on repeating days (every day, or selected weekdays). Each created task is an *occurrence*. |
| **Occurrence** | A single task (daily or range) created by a recurring task. It behaves like any other task. |
| **Task status** | *Planned*, *In progress*, *Completed* or *Failed*. See section 4. |
| **Retry** | Creating a new task from an existing (completed or failed) task, with a new schedule. The original task stays as it was. |
| **User's day** | A calendar day in the user's time zone. "Today", "end of day", etc. are always in the user's time zone. |

---

## 2. Bounded contexts

The domain splits into two parts that change for different reasons:

1. **Identity & Access**: users, registration, email verification, login, password reset, account deactivation.
2. **Task Management**: tasks, recurring tasks, statuses, retries.

Task Management only needs to know *which user* owns a task (by user id) and that user's *time zone*. It knows nothing about passwords, emails or verification.

---

## 3. Identity & Access

### 3.1 User

| Field | Notes |
|---|---|
| id | Unique identifier. |
| first name | Required. |
| last name | Required. |
| email | Required, valid format, unique across all users. |
| password | Stored only as a secure hash, never in plain text. |
| email verified | Yes/no. |
| pending email | New email waiting for verification during an email change. Empty otherwise. |
| verification code | Current code + its purpose + expiry time. At most one active code per purpose. |
| time zone | E.g. `Europe/Belgrade`. Required: it defines when a user's day starts and ends. |
| account status | *Active* or *Deactivated*. |
| deactivated at | When the account was deactivated. Empty if active. |
| registered at | When the account was created. |
| updated at | When the user's information last changed. |

### 3.2 Rules

**Registration**
- R1. A user registers with first name, last name, email, password and time zone.
- R2. Email must be unique. Registration with an email already in use is rejected.
- R3. Password policy: at least **8 characters**, containing at least **one number** and at least **one symbol** (a character that is not a letter or a digit).
- R4. After registration the email is **not verified** and a verification code is emailed.
- R4a. If the email is not verified within **30 minutes** of registration, the account is permanently deleted. The email can then be used to register again.

**Verification codes**
- R5. A code is 6 digits and expires **15 minutes** after it is created.
- R6. Requesting a new code invalidates the previous code for the same purpose.
- R7. A code can be used only once.
- R7a. There is no limit on wrong attempts: entering a wrong code only rejects that attempt.

**Login**
- R8. A user can log in only with a correct email + password **and** a verified email.
- R9. An unverified user cannot log in; they can only verify their email or request a new code.
- R10. A deactivated user who logs in within 30 days of deactivation is **reactivated** (see R17).

**Editing information**
- R11. A user can change first name, last name and time zone.
- R12. Changing email: the new email is stored as *pending* and a code is sent **to the new email**. The email changes only after that code is verified. Until then the old email stays in use. The new email must also be unique.
- R13. Changing password requires the current password.

**Password reset**
- R14. A user who forgot their password requests a reset with their email; a code is sent to that email.
- R15. With a valid code the user sets a new password.
- R16. The response to a reset request is the same whether or not the email exists, so nobody can find out which emails are registered.

**Deactivation**
- R17. A user can deactivate their account. Logging in within **30 days** reactivates it.
- R18. After 30 days without reactivation, the user **and all their tasks** are permanently deleted.
- R19. A deactivated user's tasks are kept untouched during the 30 days.

---

## 4. Task Management

### 4.1 Task

| Field | Notes |
|---|---|
| id | Unique identifier. |
| owner | The user who owns the task. Users see and change only their own tasks. |
| title | Required, non-empty. |
| description | Optional. |
| schedule | Either **daily** (one date) or **range** (start date-time + end date-time). |
| status | Planned, In progress, Completed or Failed. |
| completed at | When the task was completed. Empty otherwise. |
| recurring task | If the task is an occurrence, the recurring task that created it. Empty otherwise. |
| retried from | If the task is a retry, the task it was created from. Empty otherwise. |
| created at / updated at | Timestamps. |

### 4.2 Schedule rules
- T1. A **daily task** has one date. Its *active period* is that whole day in the user's time zone.
- T2. A **range task** has a start and an end (date + time). End must be after start. Its *active period* is from start to end.
- T3. A task cannot be created with a schedule that has already ended (no tasks for past dates).
- T3a. A task's active period is fixed in the user's time zone at the moment the task is created or its schedule is edited. If the user later changes their time zone, existing tasks keep their period; only new or re-scheduled tasks use the new time zone.

### 4.3 Statuses

```
             start of active period          user completes it
  Planned ──────────────────────────▶ In progress ─────────────────▶ Completed
                                          │
                                          │ end of active period,
                                          │ not completed
                                          ▼
                                        Failed
```

- T4. **Planned**: the active period has not started yet.
- T5. **In progress**: the active period has started and has not ended.
- T6. **Completed**: the user marked it done while it was In progress. A Planned task cannot be completed early.
- T7. **Failed**: the active period ended and the task was not completed. This happens **automatically**.
- T8. Planned → In progress and In progress → Failed are driven by time, not by the user.
- T9. Completed and Failed are **final**: they never change status again. A completion cannot be undone.

### 4.4 Editing and deleting
- T10. Only **Planned** and **In progress** tasks can be edited (title, description, schedule).
- T11. Editing a schedule follows the same rules as creating one (T2, T3), and the status is recalculated from the new schedule.
- T12. Completed and Failed tasks are read-only.
- T13. A user can delete **any** of their tasks, in any status. Deletion is permanent.
- T13a. A user can delete several selected tasks at once. Either all selected tasks are deleted, or (if any of them is not the user's) none are.

### 4.5 Retry
- T14. From a **Completed** or **Failed** task the user can create a new task. Title and description are copied; the user chooses a new schedule (which must follow T2, T3).
- T15. The new task records which task it was retried from. The original task is not changed.

### 4.6 Recurring tasks

| Field | Notes |
|---|---|
| id, owner | As for tasks. |
| title, description | Copied to each occurrence. |
| repeat rule | **Every day**, or **on selected weekdays** (one or more of Mon–Sun). "Every week" = one selected weekday. |
| occurrence schedule | **Daily** (whole day), or **range**: a start time + a duration (e.g. 09:00 for 2 hours, or 22:00 for 1 day). |
| starts on | First date occurrences may be created for. Cannot be in the past. |
| ends on | Optional last date. Empty = repeats until stopped. |
| active | Yes/no. A stopped recurring task creates no new occurrences. |

- T16. A recurring task creates a task (occurrence) for each date matching its repeat rule, between *starts on* and *ends on*. If the occurrence schedule is daily, the occurrence is a daily task for that date. If it is a range, the occurrence is a range task starting at the start time on that date and lasting the duration.
- T16a. Occurrences are created at most **1 month ahead**. Dates further in the future get their occurrence later, as time passes.
- T17. Occurrences are ordinary tasks: same statuses and rules. Completing, failing, editing or deleting one occurrence does not affect the others or the recurring task.
- T18. Editing a recurring task (title, description, repeat rule, dates) affects only occurrences that are **not yet created**, or still **Planned**. In-progress, completed and failed occurrences are untouched.
- T19. Stopping or deleting a recurring task deletes its **Planned** occurrences; other occurrences stay as history.

---

## 5. Use cases

**Identity & Access**
1. Register
2. Verify email with code
3. Resend verification code
4. Log in
5. Log out
6. View my profile
7. Edit my profile (name, time zone)
8. Change email (request + confirm with code)
9. Change password
10. Request password reset
11. Reset password with code
12. Deactivate my account

**Task Management**
13. Create a daily task
14. Create a range task
15. List my tasks (e.g. for today, for a date, by status)
16. View task details
17. Edit a task (Planned / In progress only)
18. Complete a task (In progress only)
19. Delete a task / delete several selected tasks
20. Retry a task (from Completed / Failed)
21. Create a recurring task
22. Edit a recurring task
23. Stop / delete a recurring task

**Automatic (system) processes**
- Move tasks from Planned to In progress, and from In progress to Failed, as time passes.
- Create occurrences for recurring tasks, up to 1 month ahead.
- Permanently delete accounts not verified within 30 minutes of registration.
- Permanently delete accounts deactivated more than 30 days ago.
