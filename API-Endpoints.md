# API Endpoints (frontend-consumed)

Base URL:

- `import.meta.env.VITE_URL`

Auth/session model:

- cookie/session with `credentials: "include"`

## Auth/session

- `GET init/` — Checks current session; returns user profile, role, and role-specific data (student profile or list of assigned students for guidance)
- `POST auth/login/` — Authenticates user with username and password; returns user profile and role information
- `POST auth/logout/` — Ends the user's session and clears cookies
- `POST auth/password/reset/` — Sends password reset email to the provided email address
- `POST auth/password/reset/confirm/` — Completes password reset using token and new password from reset email

## Student survey

- `GET student/survey/` — Fetches the current student's survey for their grade level, including questions, their answers, available courses, and courses already taken
- `POST student/survey/` — Saves or submits the student's survey answers; `status` parameter indicates save-as-draft (0) or submit (1)

## Guidance survey and setup

- `GET guidance/survey/` — Lists all surveys by grade level for the guidance counselor to manage
- `GET guidance/survey/:id` — Fetches a specific student's survey by student ID, including questions, their answers, available courses, and courses taken
- `POST guidance/survey/:id` — Creates a new survey record for a student (initializes answered survey)
- `PUT guidance/editsurvey/` — Updates survey settings (due date, questions, status) for a grade level

## Questions

- `GET guidance/surveyquestions/` — Lists all survey questions for the guidance counselor to manage across all grade levels
- `POST guidance/surveyquestions/` — Creates a new survey question with type, text, and metadata
- `PUT guidance/surveyquestions/` — Updates an existing survey question's properties
- `DELETE guidance/surveyquestions/` — Deletes a survey question by ID

## Courses

- `GET course/` — Lists all courses available in the system with subject, grade levels, and flags (AP, Honors, Mandatory, Double Period)
- `PUT guidance/editcourse/` — Updates course properties or removes a course from the system

## Guidance student metadata

- `GET guidance/profiles/` — Fetches all students assigned to the guidance counselor with their profile data (grade, flags, courses taken/available)
- `POST guidance/updateFlag/` — Adds or removes a student flag (transfer, enl, team, regents, ib) from a student's profile

## Meetings

- `GET guidance/meetings/` — Fetches all scheduled meetings between the guidance counselor and their students
- `PUT guidance/meetings/` — Creates a new meeting or updates an existing meeting with date, time, period, memo, and student notification flag
- `DELETE guidance/meetings/` — Cancels a scheduled meeting by ID

## Statistics

- `GET guidance/stats` — Fetches course selection statistics and analytics for the guidance dashboard; includes year-by-year data on course popularity and preference distributions

## Source files

- `src/stores/user.ts`
- `src/stores/survey.ts`
- `src/views/EditSurvey.vue`
- `src/views/EditQuestion.vue`
- `src/views/EditCourse.vue`