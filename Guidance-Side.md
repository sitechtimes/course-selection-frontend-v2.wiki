# Guidance Side

## Main routes

- `/guidance/dashboard`
- `/guidance/studentlist`
- `/guidance/surveylist`
- `/guidance/courselist`
- `/guidance/calendar`
- `/guidance/statistics`
- `/guidance/survey/:id`
- `/guidance/editCourse/:id`
- `/guidance/editSurvey/:grade`
- `/guidance/editQuestion/:id`
- `/guidance/createQuestion`
- `/guidance/PrintPage/:id`

## Student list and flags

`src/views/GuidanceStudentList.vue` + `components/Guidance/StudentTable.vue` support:

- Search, filters, sorting, and pagination
- Assigned-only or all-students view
- Flag add/remove

Implementation notes:

- Filtering and sorting are applied before pagination.
- Pagination slices the currently filtered array (default capacity is 10 rows/page).
- Toggling "view all" resets search/pagination to avoid stale page states.

Survey open flow from table:

1. Try `surveyStore.getSurvey(studentId)`
2. If missing, `surveyStore.createSurveyForStudent(studentId)`
3. Route to `/guidance/survey/:id`

## Survey and question management

`src/views/SurveyList.vue` + edit pages provide:

- Per-grade survey template editing
- Question bank listing/filtering
- Create/edit/delete question operations
- Drag-and-drop question assignment in `EditSurvey.vue`

## Course management

`src/views/CourseList.vue` + `src/views/EditCourse.vue`:

- Search/filter catalog
- Edit course metadata and flags

## Calendar and meetings

`src/views/GuidanceCalendar.vue` with `CreateEvent.vue` and `MeetingDetails.vue`:

- Weekly calendar view
- Day/period meeting grouping
- Create/edit/delete meetings
- Optional student email notification
- Printable meeting ticket (`PrintPage.vue`)

## Statistics

`src/views/GuidanceStats.vue` toggles:

- Bar chart of pick counts (`BarChart.vue`)
- Pie chart of rank distributions (`PieChart.vue`)

Data source: `userStore.fetchStats()`.