# Stores

This page goes over the functions and data that each store contains. For more information on the structure and fields of the data saved, view the page on [data structures](./Data-Structures-v2.md).

**Note:** This project uses **Pinia setup-style stores**. The `$reset()` behavior is implemented explicitly in each store.

* [User Store](#user-store)
  * [State](#state)
  * [Actions](#actions)
* [Survey Store](#survey-store)
  * [State](#state-1)
  * [Actions](#actions-1)

# User Store

File: `src/stores/user.ts`

The user store handles session bootstrap, authentication lifecycle, user profile and role state, guidance-specific datasets (students, meetings, statistics), and shared utilities like fetch helpers and popup notifications.

## State

The user store's state contains the following fields:

```typescript
interface UserStoreState {
  loading: boolean
  profileID: number
  initComplete: boolean
  isAuth: boolean
  firstName: string
  lastName: string
  email: string
  isGuidance: boolean
  student: Student
  courseList: Course[]
  students: number[]                // Only the guidance counselor's students
  allStudents: GuidanceStudent[]     // All students in the system
  meetings: Meeting[]
  meetingsFetched: boolean
  popup: {
    error: boolean
    message: string
    update: boolean
  }
}
```

**Field Descriptions:**

- **`loading`**: Indicates when async operations (fetch calls) are in progress.
- **`profileID`**: Unique identifier for the currently logged-in user.
- **`initComplete`**: Tracks whether the store has completed its initial bootstrap.
- **`isAuth`**: Boolean flag indicating whether the user is authenticated.
- **`firstName`, `lastName`, `email`**: User profile information populated at login.
- **`isGuidance`**: Boolean distinguishing between guidance counselor (`true`) and student (`false`) roles.
- **`student`**: Populated for student users; contains their profile, courses, and meeting info. For guidance users, this remains empty.
- **`courseList`**: List of available courses (primarily for guidance context).
- **`students`**: Array of student IDs assigned to the guidance counselor (guidance-only).
- **`allStudents`**: Complete list of all students in the system with full profile data (guidance-only).
- **`meetings`**: Array of `Meeting` objects for guidance counselors to manage student appointments.
- **`meetingsFetched`**: Flag to prevent redundant meeting data fetches.
- **`popup`**: Reactive notification object for displaying success/error messages to the user.

## Actions

### Authentication Actions

#### `init()`

Called automatically by the router guard on app startup. Fetches the user's session data from the `/init/` endpoint.

**Behavior:**

- Sets `initComplete` to `true`
- If response is not OK or returns 204 (no session), returns early without populating auth state
- On successful response:
  - Populates `profileID`, `firstName`, `lastName`, `email`, and `isGuidance`
  - For guidance users: calls `getStudents()` to fetch assigned students
  - For student users: populates the `student` field and checks if survey is finalized
  - Sets `isAuth` to `true`

```typescript
async function init() {
  const res = await fetchData("init/")
  initComplete.value = true
  if (!res.ok || res.status === 204) return
  const data = await res.json()
  profileID.value = data.id
  firstName.value = data.firstName[0].toUpperCase() + data.firstName.slice(1).toLowerCase()
  lastName.value = data.lastName[0].toUpperCase() + data.lastName.slice(1).toLowerCase()
  email.value = data.email
  isGuidance.value = data.isGuidance
  if (isGuidance.value) {
    students.value = data.profile
    await getStudents()
  } else {
    student.value = data.profile
    if (student.value.status === "Finalized") surveyStore.open = false
  }
  isAuth.value = true
}
```

#### `login(username: string, password: string)`

Authenticates the user via username and password. Called from the login form.

**Behavior:**

- Validates that both username and password are provided
- Sends credentials to `/auth/login/` endpoint (username is normalized to lowercase, stripping domain if present)
- On success:
  - Populates user profile fields (`profileID`, `firstName`, `lastName`, `email`, `isGuidance`)
  - For guidance users: calls `getStudents()`
  - For students: sets the `student` profile and determines survey availability based on status
  - Sets `isAuth` to `true` and redirects to the appropriate dashboard
- On error: displays the error message via popup

#### `logout()`

Clears all user state and redirects to home page.

**Behavior:**

- Calls `/auth/logout/` endpoint with POST method
- Resets both the user store (`$reset()`) and survey store (`surveyStore.$reset()`)
- Displays success notification
- Redirects to `/` (home page)

#### `resetPassword(email: string)`

Initiates password reset flow by sending a reset email.

**Behavior:**

- Validates email is not empty
- POSTs to `/auth/password/reset/` with the email address
- On success: displays confirmation message
- On error: displays error message from backend

#### `resetPasswordConfirm(new_password1: string, new_password2: string, token: string, uid: string)`

Completes password reset using token from email link.

**Behavior:**

- Validates passwords match and are not empty
- Validates token and uid are present
- POSTs to `/auth/password/reset/confirm/` with new passwords and reset token
- Handles edge cases like "token already used" or validation errors
- Returns boolean indicating success/failure for router navigation

### Guidance Data Actions

#### `getStudents()`

Fetches all students assigned to the guidance counselor and populates the `allStudents` field.

```typescript
async function getStudents() {
  const res = await fetchData("guidance/profiles/")
  const data = await res.json()
  allStudents.value = data
}
```

#### `getCourses()`

Fetches the list of all courses available in the system.

```typescript
async function getCourses() {
  const res = await fetchData("course/")
  const data = await res.json()
  if (!res.ok) throw new Error("Failed to fetch courses")
  return data
}
```

#### `getSurveys()`

Fetches all surveys for guidance context (used on guidance survey management pages).

```typescript
async function getSurveys() {
  const res = await fetchData("guidance/survey/")
  const data = await res.json()
  if (!res.ok) throw new Error("Failed to fetch surveys")
  return data
}
```

#### `getQuestions()`

Fetches all survey questions available for guidance counselors to manage/edit.

```typescript
async function getQuestions() {
  const res = await fetchData("guidance/surveyquestions/")
  const data = await res.json()
  if (!res.ok) throw new Error("Failed to fetch surveys")
  return data
}
```

#### `createQuestion(question: Question)`

Creates a new survey question.

**Parameters:**

- `question`: A `Question` object with all required fields

**Behavior:**

- POSTs to `/guidance/surveyquestions/` with the question object
- Returns the created question with its backend-assigned ID

#### `deleteQuestion(id: number)`

Deletes a survey question by ID.

**Parameters:**

- `id`: The question ID to delete

**Behavior:**

- DELETEs `/guidance/surveyquestions/` with the question ID
- Returns confirmation from backend

#### `changeFlag(student: GuidanceStudent, flag: string, remove: boolean = false)`

Updates a student's flag status (transfer, enl, team, regents, ib, etc.).

**Parameters:**

- `student`: The `GuidanceStudent` object to update
- `flag`: The name of the flag to toggle (e.g., "transfer", "enl")
- `remove`: If `true`, removes the flag; if `false`, adds it

**Behavior:**

- POSTs to `/guidance/updateFlag/` with the student ID, flag name, and remove flag
- On success: updates the matching student in `allStudents` with the returned data
- Returns the updated student data

```typescript
async function changeFlag(
  student: GuidanceStudent,
  flag: string,
  remove: boolean = false
) {
  const res = await fetchData("guidance/updateFlag/", "POST", {
    id: student.id,
    flag: flag,
    remove,
  })
  const data = await res.json()
  if (!res.ok) return data
  const index = allStudents.value.findIndex((s) => s.id === student.id)
  allStudents.value[index] = {
    ...allStudents.value[index],
    ...data,
  }
  return data
}
```

#### `getMeetings()`

Fetches all meetings scheduled for the guidance counselor's students.

**Behavior:**

- GETs from `/guidance/meetings/`
- Parses date strings into JavaScript `Date` objects
- Populates `meetings` array and sets `meetingsFetched` to `true`

```typescript
async function getMeetings() {
  const res = await fetchData("guidance/meetings/")
  if (!res.ok) return await res.json()
  const data = await res.json()

  meetings.value = data.map((meeting: Meeting) => {
    meeting.date = new Date(meeting.date)
    return meeting
  })
  meetingsFetched.value = true
}
```

#### `changeMeeting(deleteMeeting: boolean, meeting_id?: number, student_id?: number, date?: string, period?: number, memo?: string, notify?: boolean)`

Creates, updates, or deletes a meeting record.

**Parameters:**

- `deleteMeeting`: If `true`, deletes the meeting; otherwise creates or updates
- `meeting_id`: ID of existing meeting (for updates/deletes)
- `student_id`: ID of student the meeting is for
- `date`: ISO date string for the meeting
- `period`: Period/time slot for the meeting
- `memo`: Optional notes for the meeting
- `notify`: Whether to send a notification to the student

**Behavior:**

- Calls `/guidance/meetings/` with PUT (create/update) or DELETE method
- Returns updated meetings list with parsed dates

#### `fetchStats()`

Fetches course selection statistics for guidance dashboard.

**Returns:** An object with:

- `years`: Array of year values available in the stats
- `data`: Array of `Stats` objects containing year-by-year analytics

```typescript
async function fetchStats() {
  const res = await fetchData("guidance/stats")
  const data = await res.json()
  if (!res.ok) return { years: [], data: [] }
  return { years: data.map((item: Stats) => item.year), data: data }
}
```

### Utility Actions

#### `setPopup(message: string, error: boolean = false)`

Displays a notification popup to the user.

**Parameters:**

- `message`: Text to display in the popup
- `error`: If `true`, styles as error (red); if `false`, styles as success (green)

**Behavior:**

- Clears existing popup and toggles the update flag to trigger reactive updates
- Sets the message and error status

#### `$reset()`

Clears all user state for logout.

```typescript
function $reset() {
  profileID.value = 0
  initComplete.value = false
  isAuth.value = false
  firstName.value = ""
  lastName.value = ""
  email.value = ""
  isGuidance.value = false
  student.value = {} as Student
}
```

---

# Survey Store

File: `src/stores/survey.ts`

The survey store manages the complete survey lifecycle for both students and guidance counselors: loading surveys, maintaining editable answer state, detecting changes, validating required questions, and persisting updates.

## State

The survey store's state contains the following fields:

```typescript
interface SurveyStoreState {
  loaded: boolean
  open: boolean
  coursesTaken: Course[]
  coursesAvailable: Course[]
  survey: Survey
  answers: Answer[]
  selectedCourses: Course[]
  changes: Answer[]
  missingAnswers: number[]
}
```

**Field Descriptions:**

- **`loaded`**: Indicates whether survey data has been successfully fetched and is ready for display.
- **`open`**: Boolean flag determining whether the survey is still available for editing (based on due date and finalization status).
- **`survey`**: The `Survey` object containing the list of questions and original answers for comparison.
- **`answers`**: Current working copy of the survey answers, editable by the user. Parsed from JSON string on load.
- **`selectedCourses`**: Array of `Course` objects that the student has ranked in their final preference question.
- **`changes`**: Tracks which answers have been modified since the survey was loaded (used to detect unsaved changes).
- **`coursesTaken`**: List of courses the student has already completed.
- **`coursesAvailable`**: List of courses available for the student to select from.
- **`missingAnswers`**: Array of question IDs that are required but still empty (populated when `checkAnswers()` runs).

## Actions

### `getSurvey(id: number = 0)`

Loads a survey and its related course data for display and editing.

**Parameters:**

- `id`: Student ID (for guidance context). If `0` or omitted, loads the student's own survey.

**Behavior:**

- Fetches from `/student/survey/` (student context) or `/guidance/survey/{id}` (guidance context)
- On failure: sets `open` to `false` and returns
- On success:
  - Populates `survey` with the fetched survey data
  - Updates `userStore.student.status` to reflect current survey status
  - Parses the survey's answers JSON and stores in `answers`
  - Populates `coursesAvailable` and `coursesTaken`
  - Extracts the final ranked courses from the FINAL question answer
  - Sets `loaded` to `true`

```typescript
async function getSurvey(id: number = 0) {
  const res = await fetchData(
    id === 0 ? "student/survey/" : `guidance/survey/${id}`,
  )
  if (!res.ok) return (open.value = false)
  const data: SurveyData = await res.json()
  survey.value = data.survey
  userStore.student.status = survey.value.status
  answers.value = JSON.parse(JSON.stringify(data.survey.answers))
  coursesAvailable.value = data.coursesAvailable
  coursesTaken.value = data.coursesTaken
  const finalQuestion = data.survey.questions.find(
    (q) => q.questionType === "FINAL",
  )
  const finalAnswer = data.survey.answers.find(
    (a) => a.question === finalQuestion.id,
  )
  selectedCourses.value = finalAnswer.answer
    .map((ans) => data.coursesAvailable.find((c) => c.id === ans.course))
    .flat()
  loaded.value = true
}
```

### `saveSurvey(status: number)`

Persists survey answers and status to the backend. Called when the student saves (draft) or submits the survey.

**Parameters:**

- `status`: `0` for save-as-draft, `1` or higher for submit (guidance users use `2` for "finalized")

**Behavior:**

- For students: first calls `checkAnswers()` to detect changes; if no changes and status is 0 (draft), displays "No changes detected" message
- POSTs to `/student/survey/` or `/guidance/survey/{id}` with:
  - `answers`: The changed answers array
  - `notes`: (Guidance only) guidance counselor notes from survey
  - `status`: The submission status
- On success:
  - Updates the local survey answers to match what was just persisted
  - Clears the `changes` array
  - Displays appropriate success message
  - For draft saves: sets `open` to `false` to prevent further edits
  - For submissions: updates `userStore.student.status` and redirects to dashboard or student list

```typescript
async function saveSurvey(status: number) {
  if (!checkAnswers() && !userStore.isGuidance && status === 0)
    return userStore.setPopup("No changes detected.")
  const res = await fetchData(
    userStore.isGuidance
      ? `guidance/survey/${router.currentRoute.value.params.id}`
      : "student/survey/",
    "POST",
    {
      answers: changes.value,
      notes: userStore.isGuidance ? survey.value.guidanceNotes : undefined,
      status: status || undefined,
    },
  )
  survey.value.answers = JSON.parse(JSON.stringify(answers.value))
  changes.value = []
  if (!res.ok) return
  userStore.setPopup(
    `Survey successfully ${status === 0 ? "saved" : "submitted"}.`,
  )
  if (status === 0) return (open.value = false)
  userStore.student.status = await res.json()
  if (userStore.isGuidance) return router.push("/guidance/studentlist")
  router.push("/student/dashboard")
}
```

### `createSurveyForStudent(id: number)`

Creates a new answered survey for a student (guidance context only). Used when a guidance counselor starts a new survey for a student.

**Parameters:**

- `id`: Student ID to create the survey for

**Behavior:**

- POSTs to `/guidance/survey/{id}`
- On failure: displays error and throws exception
- On success:
  - Populates `survey`, `answers`, `coursesAvailable`, `coursesTaken`
  - Sets `open` to `true` so the survey can be edited immediately

```typescript
async function createSurveyForStudent(id: number) {
  const res = await fetchData(`guidance/survey/${id}`, "POST")

  if (!res.ok) {
    userStore.setPopup("Failed to create survey.")
    throw new Error("Creation failed")
  }

  const data = await res.json()

  survey.value = data.survey
  answers.value = JSON.parse(JSON.stringify(data.survey.answers))
  coursesAvailable.value = data.coursesAvailable
  coursesTaken.value = data.coursesTaken

  open.value = true
}
```

### `checkAnswers()`

Validates the survey for completeness and detects changes from the original state.

**Behavior:**

- Compares `answers` against `survey.answers` to find changed fields; populates `changes` array
- Iterates through all answers (except last 2, which are guidance-only fields):
  - For `null` answers: skipped (considered incomplete but optional by default)
  - For array answers (rankings): checks if length or content differs from original
  - For string answers: performs exact string comparison
  - For `OPTIONAL` questions: skipped from missing validation
  - For non-optional questions: if empty/null/blank string, adds question ID to `missingAnswers`
- Returns boolean: `true` if changes exist, `false` if survey is unchanged

```typescript
function checkAnswers() {
  changes.value = answers.value.filter((ans) => {
    const old = survey.value.answers.find((q) => q.question === ans.question)
    if (ans.answer === null) return false
    if (typeof ans.answer === "object")
      return (
        ans.answer.length !== old.answer.length ||
        ans.answer.some((item, i) => item.course !== old.answer[i].course)
      )
    return ans.answer !== old.answer
  })
  missingAnswers.value = answers.value
    .slice(0, -2)
    .filter((ans) => {
      let q = survey.value.questions.find((q) => q.id === ans.question)
      if (ans.answer === null) return true
      if (q.status === "OPTIONAL") return false
      if (typeof ans.answer === "object") return ans.answer.length === 0
      if (typeof ans.answer === "string") return ans.answer.trim() === ""
      return false
    })
    .map((ans) => ans.question)
  return changes.value.length > 0
}
```

### `$reset()`

Clears all survey state for logout.

```typescript
function $reset() {
  open.value = true
  loaded.value = false
  missingAnswers.value = []
  coursesTaken.value = []
  coursesAvailable.value = []
  survey.value = {} as Survey
  answers.value = []
}
```

---

## Networking Pattern

Both stores use a shared fetch pattern:

```typescript
async function fetchData(url: string, method?: string, body?: any) {
  const options: RequestInit = { credentials: "include" }
  if (method) {
    options["method"] = method
    options["headers"] = { "Content-Type": "application/json" }
    options["body"] = JSON.stringify(body)
  }
  return await fetch(import.meta.env.VITE_URL + url, options)
}
```

**Key points:**

- `credentials: "include"` ensures session cookies are sent with every request (for session-based auth)
- Base URL is read from `import.meta.env.VITE_URL` (e.g., `http://localhost:8000/`)
- Responses are manually checked with `.ok` property and manually parsed as JSON