# Student Side

## Main routes

- `/student/dashboard`
- `/student/survey`
- `/student/survey/review`
- `/student/survey/closed`

## Dashboard

`src/views/StudentDashboard.vue` provides:

- Welcome state and account status
- Survey due date and survey status
- Meeting reminder info
- Entry points to survey and course info

## Survey page

`src/views/SurveyPage.vue` renders one question at a time.

Navigation through questions is index-based (`currentIndex`) with back/next controls.

Component dispatch by `questionType`:

- `GENERAL` → `components/Survey/General.vue`
- `BOOLEAN` → `components/Survey/Boolean.vue`
- `DROPDOWN` → `components/Survey/Dropdown.vue`
- subject types (`MATH`, `ENGLISH`, etc.) → `components/Survey/Checkbox.vue`

## Review page

`src/views/ReviewSurvey.vue`:

- renders all questions and answers
- validates required fields (`surveyStore.missingAnswers`)
- submits via `surveyStore.saveSurvey(1)`

Students may return to review/edit before final closure; the review page acts as both pre-submit confirmation and later revision entry.

## Closed page

`src/views/ClosedSurvey.vue` is read-only and used when survey editing is closed/finalized.

## Unsaved-changes guards

Student survey pages use:

- `onBeforeRouteLeave`
- `window.beforeunload`

to warn about accidental navigation without saving.