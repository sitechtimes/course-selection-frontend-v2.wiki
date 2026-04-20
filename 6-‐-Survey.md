# Survey System 

This page explains how surveys are displayed, how survey questions map to answers, how answer records are created and saved, and describes the survey-related components.

- [Overview](#overview)
- [Survey Data Loading](#survey-data-loading)
- [Question-Answer Matching](#question-answer-matching)
- [Answer Creation and Management](#answer-creation-and-management)
- [Change Detection and Validation](#change-detection-and-validation)
- [Save and Submit](#save-and-submit)
- [Ranking Behavior](#ranking-behavior)
- [Survey Components](#survey-components)
- [Unsaved Changes Protection](#unsaved-changes-protection)

## Overview

The survey system is the core workflow of the application. Students answer questions organized by subject, rank course preferences, and submit for guidance counselor review. Guidance counselors can edit, review, and finalize student surveys.

**Key Stores:**

- `useSurveyStore` — manages survey state, answers, validation, and persistence
- `useUserStore` — tracks survey status and unlock conditions

**Key Views:**

- `SurveyPage.vue` — student editing (one question at a time)
- `ReviewSurvey.vue` — pre-submission review (all questions visible)
- `ClosedSurvey.vue` — read-only view when locked or due date passed

## Survey Data Loading

**Primary Action:** `surveyStore.getSurvey(id?)` in `src/stores/survey.ts`

**Endpoints:**

- Student context (no `id`): `GET /student/survey/`
- Guidance context (with `id`): `GET /guidance/survey/:id`

**Response Structure:**

```typescript
{
  survey: Survey                  // Full survey with questions and original answers
  coursesAvailable: Course[]      // Courses the student can select
  coursesTaken: Course[]          // Courses already completed
}
```

**Store State Updated:**

- `survey` — the full survey object with questions
- `answers` — parsed copy of survey answers for editing (v-model binding)
- `coursesAvailable` — filtered course list for each subject question
- `coursesTaken` — display only; not selectable
- `selectedCourses` — derived from final ranking answer (convenience)
- `loaded` — set to `true` when ready for display

## Question-Answer Matching

Surveys contain two arrays that work together:

**Questions Array** (`survey.questions[]`)

```typescript
interface SurveyQuestion {
  id: number
  question: string
  questionType: 'GENERAL' | 'BOOLEAN' | 'DROPDOWN' | 'MATH' | 'ENGLISH' | ... | 'FINAL'
  status: 'OPTIONAL' | 'STANDARD' | 'CLASS'
  classReferenced?: string       // For CLASS status questions (e.g., "AP Comp Sci")
  options?: string[]             // For DROPDOWN type
}
```

**Answers Array** (`survey.answers[]`)

```typescript
interface Answer {
  question: number               // Question ID this answer corresponds to
  answer: string | Rank[] | null // String for GENERAL/BOOLEAN, Rank[] for selections, null if empty
}
```

**Matching Logic:**

- Each `Answer` has a `question` field that references a `SurveyQuestion` by `id`
- When rendering a question, find its corresponding answer by matching `question.id === answer.question`
- When displaying answers, iterate through questions and look up the matching answer

**Example:**

```typescript
const question = survey.value.questions[0]  // { id: 5, question: "Name a course...", ... }
const answer = answers.value.find(a => a.question === question.id)
// answer = { question: 5, answer: "AP Comp Sci" }
```

## Answer Creation and Management

### Initial Answer Objects

When a student starts a survey via `surveyStore.getSurvey()`, the backend provides a survey object with a pre-populated answers array. This array includes three "special" answers that don't correspond to questions:

```typescript
// These are created server-side, not in the component:
allChosen = {
  question: "allChosenCourses",  // Special ID
  answer: []                       // Final course ranking (Rank[])
}

noteToGuidance = {
  question: "noteToGuidance",     // Special ID
  answer: ""                       // Student note to guidance
}

guidanceFinalNote = {
  question: "guidanceFinalNote",  // Special ID
  answer: ""                       // Guidance note to themselves
}
```

These exist because:

- Final course ranking is not a survey question; it's a composite of all ranked selections
- Notes are not questions; they're messages between student and counselor

### Answer Creation on Question Encounter

When a survey component (e.g., `General.vue`, `Checkbox.vue`) first renders, it checks if its answer already exists. If not, it creates one:

**Pattern in Survey Components:**

```typescript
// Example from General.vue
const index = surveyStore.answers.findIndex(a => a.question === question.id)

if (index < 0) {
  // Answer doesn't exist yet; create it
  const newAnswer = {
    question: question.id,
    answer: ""  // Empty string for GENERAL questions
  }
  surveyStore.answers.push(newAnswer)
}

// Now bind to v-model
// <input v-model="surveyStore.answers[index].answer" />
```

**Different Answer Types by Question Type:**

- **GENERAL, BOOLEAN, DROPDOWN:** `answer` is a `string`
- **Subject categories (MATH, ENGLISH, etc.):** `answer` is a `Rank[]` array (ranked course selections)
- **FINAL:** Special `answer` is a `Rank[]` containing all final course preferences
- **Special fields (noteToGuidance, guidanceFinalNote):** `answer` is a `string`

### Answer Updates via V-Model

When students interact with survey components, `v-model` bindings automatically update answers:

```typescript
// In General.vue
<input 
  v-model="surveyStore.answers[index].answer"
  @input="surveyStore.answers[index].answer = $event.target.value"
/>
```

This two-way binding ensures answers are always in sync with user input without manual update logic.

## Change Detection and Validation

**Primary Action:** `surveyStore.checkAnswers()`

This function runs when the user clicks "Save" or "Submit". It computes two things:

### 1. Change Detection (`changes` array)

Compares current `answers` against the original `survey.answers` to find what changed:

```typescript
changes.value = answers.value.filter((ans) => {
  const original = survey.value.answers.find(q => q.question === ans.question)
  if (ans.answer === null) return false  // Null is not a change
  
  if (typeof ans.answer === "object") {
    // For Rank[] answers: check length and content
    return (
      ans.answer.length !== original.answer.length ||
      ans.answer.some((item, i) => item.course !== original.answer[i].course)
    )
  }
  
  // For string answers: exact comparison
  return ans.answer !== original.answer
})
```

**Used for:** Preventing "no changes detected" false saves when students click save without modifying anything.

### 2. Missing Answer Validation (`missingAnswers` array)

Identifies which required questions are still unanswered:

```typescript
missingAnswers.value = answers.value
  .slice(0, -2)  // Exclude last 2 special fields (guidance notes)
  .filter((ans) => {
    const question = survey.value.questions.find(q => q.id === ans.question)
  
    // Skip optional questions
    if (question.status === "OPTIONAL") return false
  
    // Check for empty answers
    if (ans.answer === null) return true
    if (typeof ans.answer === "object") return ans.answer.length === 0
    if (typeof ans.answer === "string") return ans.answer.trim() === ""
  
    return false
  })
  .map(ans => ans.question)  // Return question IDs
```

**Validation Rules:**

- `OPTIONAL` status questions: always pass (can be blank)
- `STANDARD` or `CLASS` questions: must have an answer
- String answers: trimmed and checked for emptiness
- Array answers (rankings): must have at least one item
- `null` or `undefined`: treated as missing

**Blocking:** If `missingAnswers.length > 0` and user tries to submit (not save), submission is blocked and `missingAnswers` is displayed for correction.

## Save and Submit

**Primary Action:** `surveyStore.saveSurvey(status)`

### Parameters

- `status: number`
  - `0` — save as draft (keeps survey open for editing)
  - `1` — submit for student; finalize for guidance
  - Other values indicate guidance-specific statuses

### Request Payload

```typescript
{
  answers: Answer[]              // Only the changed answers
  notes?: string                 // (Guidance only) counselor notes
  status: number                 // Submit status
}
```

### Endpoints

- Student save/submit: `POST /student/survey/`
- Guidance save/finalize: `POST /guidance/survey/:id`

### Behavior

**Before Save:**

- For students with `status === 0` (draft), calls `checkAnswers()` to ensure changes exist
- If no changes, displays "No changes detected" and returns

**After Save:**

- On success:

  - Updates local `survey.answers` to reflect what was persisted
  - Clears `changes` array
  - Displays success message (saved/submitted)
  - For draft (`status === 0`): sets `surveyStore.open = false` to prevent further edits
  - For submit (`status === 1`): updates `userStore.student.status` and redirects to dashboard
- On failure:

  - Displays error message
  - Keeps survey open for retry

## Ranking Behavior

### How Rankings Work

Ranking occurs in two places:

1. **Subject Question Ranking** — within each subject (Math, English, etc.)
2. **Final Preference Ranking** — all ranked courses combined for final submission

### Question → Ranking Flow

When a student selects a course in a subject question (Checkbox component):

```typescript
// User checks "AP Comp Sci"
// In Checkbox.vue:
selectedCourses.push(apCompSciCourse)
rankings.preference.push({
  course: apCompSciCourse.id,
  rank: rankings.preference.length + 1  // Assign to bottom of list
})
```

### Drag-and-Drop Reordering

The `Draggable.vue` component allows students to reorder ranked courses.

**Reordering Logic:**

When a course is moved from rank A to rank B:

**If promoting (A > B, i.e., moving up):**

- Course's new rank = B
- Any course with rank >= B and < A gets rank += 1 (pushed down)
- Example: Moving rank 6 to rank 2 → ranks 2,3,4,5 shift down to 3,4,5,6

**If demoting (A < B, i.e., moving down):**

- Course's new rank = B
- Any course with rank > A and <= B gets rank -= 1 (pushed up)
- Example: Moving rank 3 to rank 6 → ranks 4,5,6 shift up to 3,4,5

### Read-Only Ranking Display

When survey is locked (`surveyStore.open === false`):

- `ClosedRank.vue` — displays subject-specific rankings (read-only list)
- `ClosedFinalRank.vue` — displays final combined ranking (read-only list)

## Survey Components

All survey components live in `src/components/Survey/`.

### `General.vue` — Text Input Questions

**Question Type:** `GENERAL`

Displays free-text input questions with optional multi-line support.

**Props:**

- `question: SurveyQuestion` — the question to display
- `isDisabled: boolean` — if `true`, disables input (survey locked)

**Answer Type:** `string`

**Behavior:**

- On first render: checks if answer exists; creates if missing
- Binds input to `surveyStore.answers[index].answer` via v-model
- Automatically updates answer as user types

```vue
<input 
  v-model="surveyStore.answers[foundIndex].answer"
  :disabled="isDisabled"
/>
```

### `Boolean.vue` — Yes/No Questions

**Question Type:** `BOOLEAN`

Displays binary yes/no questions with two-button interface.

**Props:**

- `question: SurveyQuestion` — the question to display
- `isDisabled: boolean` — if `true`, disables buttons

**Answer Type:** `string` (values: "true", "false", or empty)

**Special Behavior — CLASS Status:**

If `question.status === "CLASS"`, this question refers to a specific course (e.g., "Are you interested in AP Comp Sci?").

When user selects "yes":

- The course name from `question.classReferenced` is added to final ranking

When user selects "no":

- The course is removed from final ranking

```typescript
// In watcher on answer change:
if (question.value.status === "CLASS") {
  if (answer === "true") {
    // Add course to final ranking
    finalRanking.push({
      course: getCourseIdFromName(question.classReferenced),
      rank: finalRanking.length + 1
    })
  } else {
    // Remove course from final ranking
    finalRanking = finalRanking.filter(r => r.courseName !== question.classReferenced)
  }
}
```

### `Dropdown.vue` — Single-Select Questions

**Question Type:** `DROPDOWN`

Displays dropdown/select lists with predefined options.

**Props:**

- `question: SurveyQuestion` — the question; `options` field contains choices
- `isDisabled: boolean` — if `true`, disables dropdown

**Answer Type:** `string` (the selected option)

**Behavior:**

- Renders `<select>` with options from `question.options`
- V-model binding updates answer as user selects

### `Checkbox.vue` — Subject-Specific Course Selection

**Question Type:** Subject category name (e.g., `MATH`, `ENGLISH`, `SCIENCE`)

Displays a list of courses for a subject and allows multi-select. Often paired with `Draggable.vue` for ranking.

**Props:**

- `question: SurveyQuestion` — identifies the subject
- `choices: Course[]` — filtered courses for this subject
- `color: string` — "blue" (student) or "green" (guidance) for UI styling

**Answer Type:** `Rank[]` — array of ranked course selections

```typescript
interface RankedCourse {
  course: number  // Course ID
  rank: number    // Position (1 = highest preference)
}
```

**Behavior:**

On component mount, finds or creates answer:

```typescript
const index = surveyStore.answers.findIndex(a => a.question === question.id)
if (index < 0) {
  surveyStore.answers.push({
    question: question.id,
    answer: []  // Empty Rank[] array
  })
}
```

**Optional Question Handling:**

If `question.status === "OPTIONAL"`, displays a "Not Interested" button:

- If clicked: disables course options, clears any selections, removes from ranking
- If unchecked: re-enables course options, survey behaves normally

**Selection Logic:**

When user checks a course:

```typescript
if (!isSelected(course)) {
  newRanking.push({
    course: course.id,
    rank: newRanking.length + 1  // Bottom of list
  })
}
```

When user unchecks a course:

```typescript
if (isSelected(course)) {
  const removedRank = getRank(course)
  newRanking = newRanking.filter(r => r.course !== course.id)
  // Re-rank remaining: shift any rank > removed down by 1
  newRanking.forEach(r => {
    if (r.rank > removedRank) r.rank -= 1
  })
}
```

### `Draggable.vue` — Drag-and-Drop Ranking

**Used in:** `Checkbox.vue` (subject rankings) and `ReviewSurvey.vue` (final ranking)

Provides drag-and-drop interface to reorder ranked courses.

**Props:**

- `courses: Rank[]` — the ranked courses (from answer.answer)
- `index: number` — position of this question in survey (for lookup)
- `color: string` — "blue" or "green" for styling

**Display:**

Creates a numbered slot for each rank:

```vue
<div class="rank-slot" v-for="rankNum in courses.length" :key="rankNum">
  <div class="rank-number">{{ rankNum }}</div>
  <div class="course-name" draggable>
    {{ getCourseNameByRank(rankNum) }}
  </div>
</div>
```

**Drag Logic:**

When course is dropped into new position:

- Compute old rank and new rank
- If promoting (moving up): shift courses between new and old down by 1
- If demoting (moving down): shift courses between old and new up by 1
- Update all affected ranks in answer array

### `ClosedRank.vue` — Display Subject Rankings (Locked)

**Used in:** `ClosedSurvey.vue` for subject-specific rankings

Shows ranked courses after survey is locked.

**Props:**

- `courses: Rank[]` — the ranked courses
- `label: string` — subject name

**Display:**

Simple list of courses ordered by rank:

```vue
<ol>
  <li v-for="rank in courses" :key="rank.course">
    {{ getCourseNameById(rank.course) }}
  </li>
</ol>
```

Read-only; no drag-and-drop.

### `ClosedFinalRank.vue` — Display Final Rankings (Locked)

**Used in:** `ClosedSurvey.vue` for final preference ranking

Shows all ranked courses combined (from all subjects) after survey is locked.

**Props:**

- `courses: Rank[]` — all final ranked courses

**Display:**

Ordered list of final preferences, read-only.

### `ScrollPage.vue` — Page Navigation Buttons

Provides quick scroll-to-top and scroll-to-bottom buttons for long survey pages.

**Behavior:**

- Only shows "scroll down" button when user is near top of page
- Only shows "scroll up" button when user is near bottom of page
- Smooth scroll animation on click

## Unsaved Changes Protection

### Route Leave Guard

When student tries to navigate away from survey page:

```typescript
// In SurveyPage.vue or ReviewSurvey.vue
onBeforeRouteLeave((to, from, next) => {
  if (surveyStore.changes.length > 0) {
    const confirmed = confirm("You have unsaved changes. Leave anyway?")
    if (!confirmed) return next(false)
  }
  next()
})
```

### Browser Unload Guard

When student tries to close the tab or browser:

```typescript
// In SurveyPage.vue
watch(
  () => surveyStore.answers,
  () => {
    window.addEventListener("beforeunload", (e) => {
      if (surveyStore.changes.length > 0) {
        e.preventDefault()
        e.returnValue = ""
      }
    })
  },
  { deep: true }
)
```

Both guards trigger when `surveyStore.changes` is non-empty, preventing accidental loss of work.