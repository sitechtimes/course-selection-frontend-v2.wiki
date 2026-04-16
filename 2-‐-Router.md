# Router

Source: `src/router/index.ts`

## Public routes

- `/` → `HomePage.vue`
- `/login` → `LoginPage.vue`
- `/:pathMatch(.*)*` → `ErrorView.vue`

## Guidance routes

Parent route:

- `/guidance` with `meta: { user: "guidance", auth: true }`

Children:

- `/guidance/dashboard`
- `/guidance/studentlist`
- `/guidance/surveylist`
- `/guidance/courselist`
- `/guidance/editCourse/:id`
- `/guidance/editSurvey/:grade`
- `/guidance/editQuestion/:id`
- `/guidance/createQuestion`
- `/guidance/survey/:id`
- `/guidance/calendar`
- `/guidance/statistics`
- `/guidance/PrintPage/:id`

## Student routes

Parent route:

- `/student` with `meta: { user: "student", auth: true }`

Children:

- `/student/dashboard`
- `/student/survey`
- `/student/survey/closed`
- `/student/survey/review`

## Global guard behavior

`router.beforeEach(...)` enforces:

1. `userStore.init()` bootstrap once.
2. Redirect unauthenticated users from protected pages to `login`.
3. Redirect authenticated users away from public pages to role dashboard.
4. Block cross-role access (student vs guidance).

## Route-level data preloading

- Guidance survey route preloads survey data via `surveyStore.getSurvey(...)`.
- Guidance calendar and print routes preload meetings via `userStore.getMeetings()`.
- Student survey parent preloads survey via `surveyStore.getSurvey()`.
- Student open/closed survey child routes enforce `surveyStore.open`.

## Route intent notes

- `/student/survey`: active editing experience.
- `/student/survey/review`: full-survey review + submit screen.
- `/student/survey/closed`: read-only survey when editing is not allowed.

## Reference

- Vue Router guards documentation: https://router.vuejs.org/guide/advanced/navigation-guards.html