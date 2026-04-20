# Views and Components

This page lists out the general purposes for each view and component used in this project. It briefly covers smaller components with simpler functionality. Major views are covered in more detail in their own pages

- [Views](#views)
- [Components](#components)

## Views

File: `src/views/*.vue`

### Core Views

#### `HomePage.vue` — Landing Page

- Public landing page and greeting message
- Entry point for unauthenticated users
- Links to login or direct to dashboard if already authenticated

#### `LoginPage.vue` — Authentication

- Login form with username/password input
- Password reset flow initiation
- Error messaging for failed authentication attempts

#### `ErrorView.vue` — Error Fallback

- Displayed when user navigates to an unmatched route
- Provides user-friendly error message and navigation home

### Student Views

#### `StudentDashboard.vue` — Student Home

- Student home page with greeting message
- Displays upcoming meetings with guidance counselor
- Shows survey due date and current survey status
- Quick access to begin or continue survey

#### `SurveyPage.vue` — Survey Editing

- Where students edit their surveys
- Displays survey questions one at a time (pagination)
- Supports multiple question types (text, boolean, dropdown, ranking)
- Real-time answer tracking and change detection

#### `ReviewSurvey.vue` — Pre-Submission Review

- Review page shown before final submission (displays all questions at once)
- Used when students return to edit a previously submitted survey
- Allows confirmation of answers before final submit
- Shows validation warnings for missing required answers

#### `ClosedSurvey.vue` — Survey Locked/Read-Only

- Displayed once the survey is locked or the due date has passed
- Shows all answers but prevents editing
- Student can view final course preferences and rankings

### Guidance Views

#### `GuidanceDashboard.vue` — Guidance Home

- Guidance counselor home page with greeting message
- Quick navigation to student list, surveys, courses, and calendar
- Summary dashboard for assigned students

#### `GuidanceStudentList.vue` — Student Management

- Displays all assigned students with sortable/searchable table
- Search bar for filtering students by name or email
- Sort button for organizing by grade, name, status, or flags
- Access to individual student surveys and meeting scheduling

#### `SurveyList.vue` — Survey Management

- Lists all surveys by grade level
- Shows survey status (open/closed), due dates, and question count
- Links to edit survey questions and manage survey settings

#### `CourseList.vue` — Course Management

- Displays all courses in the system
- Shows course details (name, subject, grade levels, flags)
- Access to edit course properties or remove courses

#### `GuidanceCalendar.vue` — Meeting Calendar

- Calendar view of upcoming meetings with students
- Shows meeting date, time, period, and student information
- Create or update meeting times with individual students
- Notes/memo field for meeting details

#### `GuidanceStats.vue` — Statistics Dashboard

- Course selection statistics and analytics
- Bar charts and pie charts showing course popularity and preferences
- Filterable by year/grade level
- Helps identify trends in student course selections

#### `EditSurvey.vue` — Survey Editor

- Edit survey settings for a specific grade level
- Manage survey questions (add/remove/reorder)
- Set due dates and other survey configurations
- Preview how survey appears to students

#### `EditQuestion.vue` — Question Editor

- Edit individual survey question properties
- Change question text, type, and status (optional/required)
- Configure answer options for dropdown or checkbox questions
- Update course references for subject-specific questions

#### `CreateQuestion.vue` — Question Creator

- Form to create new survey questions
- Select question type (general text, boolean, dropdown, subject selection, ranking)
- Set question status and associated metadata
- Add to survey after creation

#### `EditCourse.vue` — Course Editor

- Edit course properties (name, subject, grade levels)
- Toggle course flags (AP, Honors, Mandatory, Double Period)
- Update course prerequisites and course codes

#### `PrintPage.vue` — Print Student Survey

- Printable version of a student's survey answers
- Used for records or accessibility purposes
- Formatted for print layout

## Components

File: `src/components/`

### `Basic/` — Fundamental UI Elements

#### `Input.vue` — Reusable Input Field

- Text input component used throughout the application
- Supports placeholder text and validation states
- Handles different input types (text, email, password, number)

#### `PopUp.vue` — Notification Toast

- Global notification/toast bar for displaying messages
- Shows success messages (green) or error messages (red)
- Auto-dismisses after a set duration
- Integrated with `useUserStore.setPopup()` for consistent messaging

### `Navbar/` — Navigation

#### `NavBar.vue` — Desktop Navigation Bar

- Desktop navbar with role-aware navigation options
- Different buttons displayed based on auth state and role (student vs guidance)
- While student is actively in survey flow, navbar surfaces **Save** and **Exit** actions
- Includes user profile menu and logout button
- Responsive design that hides on mobile

#### `MobileNav.vue` — Mobile Navigation

- Mobile-optimized navigation bar
- Hamburger menu or bottom navigation for mobile devices
- Same role-aware functionality as desktop navbar
- Appears on smaller screens while desktop navbar is hidden

### `Survey/` — Survey Question Components

#### `General.vue` — Text Input Questions

- Displays free-text input questions for surveys
- Single or multi-line text input
- Handles validation and character limits

#### `Boolean.vue` — Yes/No Questions

- Displays yes/no binary questions
- Two button interface for selecting true/false
- Clear visual indication of selected answer

#### `Dropdown.vue` — Dropdown Selection

- Displays dropdown/select questions with predefined options
- User selects one option from a list
- Used for single-choice questions with many options

#### `Checkbox.vue` — Subject-Specific Course Selection

- Displays subject-specific questions where students select interested classes
- Checkbox list of courses within a subject area
- Supports multiple selections
- Often paired with `Draggable.vue` for ranking selected courses

#### `Draggable.vue` — Drag-and-Drop Ranking

- Drag-and-drop interface for ranking courses
- Used within `Checkbox.vue` for subject preference rankings
- Also used for final course preference ranking (FINAL question type)
- Reorders items via mouse/touch interactions

#### `ClosedRank.vue` — Display Subject Rankings (Locked)

- Shows subject-specific course rankings after survey is locked
- Read-only display of the student's ranked preferences
- Cannot be edited, only viewed

#### `ClosedFinalRank.vue` — Display Final Rankings (Locked)

- Shows final course preference ranking after survey is locked
- Read-only display of all ranked courses in final preference order
- Cannot be edited, only viewed

#### `ScrollPage.vue` — Page Scroll Buttons

- Buttons to scroll to top or bottom of survey page
- Improves UX on long survey pages
- Quick navigation without manual scrolling

### `Guidance/` — Guidance-Specific Components

#### `StudentTable.vue` — Student List Table

- Displays guidance counselor's assigned students in table format
- Columns for name, grade, status, flags, and actions
- Sortable by multiple fields
- Filterable via search bar

#### `CourseTable.vue` — Course List Table

- Displays all courses in table format
- Shows course name, subject, grade levels, and flags
- Sortable and filterable
- Links to edit or delete courses

#### `QuestionsTable.vue` — Survey Questions Table

- Displays all survey questions in table format
- Shows question text, type, status, and associated grade
- Sortable and filterable
- Links to edit or delete questions

#### `SortButton.vue` — Table Sort Control

- Dropdown or button for sorting table data
- Options to sort by name, grade, status, or custom fields
- Updates table display on sort selection

#### `ChangeFlag.vue` — Student Flag Management

- Modal or form to add/remove student flags (transfer, enl, team, regents, ib)
- Checkbox interface for each available flag
- Updates student profile when changes are saved

#### `DeleteModal.vue` — Confirmation Modal

- Generic delete confirmation dialog
- Asks user to confirm before deleting a resource (course, question, meeting)
- Shows what will be deleted and any consequences

#### `CreateEvent.vue` — Meeting Scheduler

- Modal form for guidance counselor to create or update a student meeting
- Date and time picker
- Period/slot selection
- Optional memo field for meeting notes
- Notification toggle to alert student

#### `MeetingDetails.vue` — Meeting Information Display

- Displays details of a scheduled meeting
- Shows date, time, period, student name, and memo
- Edit or delete options
- Integrated with guidance calendar

#### `UpcomingMeetings.vue` — Meeting List

- Shows list of upcoming meetings for the guidance counselor
- Filtered by date (upcoming only)
- Quick view of student names, times, and dates
- Links to meeting details or calendar view

#### `WeekSelector.vue` — Date Range Picker

- Calendar/date range selector for filtering meetings or surveys
- Select specific week or custom date range
- Updates displayed content based on selection

### `Stats/` — Chart/Visualization Components

#### `BarChart.vue` — Bar Chart Display

- Chart component for displaying statistics as bars
- Shows course popularity or preference distribution
- Filterable by grade level or year
- Uses Chart.js or similar library

#### `PieChart.vue` — Pie Chart Display

- Chart component for displaying statistics as pie slices
- Shows course selection percentages or category breakdown
- Filterable by grade level or year
- Uses Chart.js or similar library

### `icons/` — Icon Components

#### `PrinterIcon.vue` — Printer Icon

- SVG or font-based printer icon
- Used on print button or print-related actions

#### `ExclamationMark.vue` — Warning/Exclamation Icon

- SVG or font-based exclamation mark icon
- Used to indicate warnings, errors, or important notices

---

## Architecture Notes

**View Layer Organization:**

- Route-level workflows start in `views/` — each view corresponds to a major user flow
- Views interact with stores (`useUserStore`, `useSurveyStore`) to fetch and update data
- Views orchestrate component composition and pass data down as props

**Component Organization:**

- Reusable, feature-specific UI lives in `components/` organized by domain
- Components are presentational; business logic lives in stores
- Shared contracts and types are defined in `types/interface.ts`
- Components communicate upward via emitted events or callback props

**Data Flow:**

- Stores manage all API calls and state
- Views fetch data from stores on mount and wire it to components
- Components display data and emit user interactions
- Navbar is always accessible; shows context-aware actions based on current route and user role