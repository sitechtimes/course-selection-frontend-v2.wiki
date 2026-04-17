# Data Structures and TypeScript Interfaces

This page goes over data structures with the help of TypeScript interfaces.

- [Brief Overview](#brief-overview)
- [Detailed Breakdown](#detailed-breakdown)

  - [Survey Data](#survey-data)
  - [Answered Survey Data](#answered-survey-data)
  - [Course Data](#course-data)
  - [Student Data](#student-data)

## Brief Overview

The frontend consumes REST-style JSON payloads , mainly through `src/stores/user.ts` and `src/stores/survey.ts`.

The general format of student survey payload data:

```txt
student {
  id
  grade
  status
  meetingDate
  description
  dueDate
}

survey {
  dueDate
  grade
  status
  guidanceNotes
  questions[] {
    id
    question
    questionType
    status
    classReferenced
    options
  }
  answers[] {
    id
    question
    answer
  }
}

coursesAvailable[] {
  id
  name
  subject
  freshman
  sophomore
  junior
  senior
  ap
  honors
  mandatoryCourse
  doublePeriod
  prerequisites
  codes
}

coursesTaken[] {
  ...Course
}
```

The general format of guidance-side data:

```txt
user/profile {
  id
  firstName
  lastName
  email
  isGuidance
}

allStudents[] {
  id
  name
  email
  grade
  status
  meetingDate
  transfer
  enl
  team
  regents
  ib
}

meetings[] {
  id
  name
  date
  memo
  grade
  email
  student
  studentId
  period
}

stats[] {
  year
  courses[] {
    course
    picks
    ranks
  }
}
```

Note: guidance data is mostly flat arrays (for example `allStudents[]`, `meetings[]`, `stats[]`) rather than nested `edges/node` structures.

## Detailed Breakdown

Reviewing TypeScript interfaces used in the project is the best way to understand data contracts.

## Survey Data

A survey object has the following properties:

```ts
export interface Survey {
  dueDate: string;
  grade: number;
  questions: Question[];
  answers: Answer[];
  status: "Completed" | "Finalized" | "In Progress" | "Not Started";
  guidanceNotes: string;
}
```

A survey contains due date, grade level, lifecycle status, optional guidance notes, question list, and answer list.

A single survey question looks like this:

```ts
export interface Question {
  id: number;
  question: string;
  questionType: "BOOLEAN" | "FINAL" | "NOTE" | "GENERAL" | "DROPDOWN" | Subject;
  status: "OPTIONAL" | "STANDARD" | "CLASS";
  classReferenced: Pick<Course, "id" | "name" | "subject"> | null;
  options: string[] | null;
}
```

`questionType` determines rendering strategy:

- `GENERAL`: text input style question
- `BOOLEAN`: yes/no style question
- `DROPDOWN`: predefined option list
- subject types (`MATH`, `ENGLISH`, etc.): course-pick/ranking question
- `FINAL`: overall final ranking section

Question `status` values:

- `STANDARD`: regular required behavior
- `OPTIONAL`: may be left unanswered
- `CLASS`: question is tied to class metadata (`classReferenced`)

`Subject` is limited to:

- `ENGLISH`, `SS`, `MATH`, `SCIENCE`, `LANG`, `TECH`, `ARTS`, `PE`

## Answered Survey Data

Answers are represented by:

```ts
export interface Answer<T = string | boolean | null | Rank[]> {
  id: number;
  question: number;
  answer: T;
}

export interface Rank {
  course: number;
  rank: number;
}
```

Key details:

- `question` links answer → question id.
- `answer` can be primitive (`string`, `boolean`, `null`) or ranked list (`Rank[]`) depending on question type.
- Ranked answers store course ids and rank positions.

Survey status values indicate completion stage:

- `In Progress`: user is still working
- `Completed`: survey was submitted
- `Finalized`: guidance finalized and locked
- `Not Started`: no active progress

## Course Data

A course object is:

```ts
export interface Course {
  id: number;
  name: string;
  subject: Subject;
  freshman?: boolean;
  sophomore?: boolean;
  junior?: boolean;
  senior?: boolean;
  description?: string;
  ap?: boolean;
  honors?: boolean;
  mandatoryCourse?: boolean;
  doublePeriod?: boolean;
  prerequisites?: string[];
  codes?: string[];
}
```

`id` is the unique identifier used throughout ranking/answer objects.

`subject` uses the shared `Subject` union.

Grade booleans and course flags (`ap`, `honors`, `mandatoryCourse`, etc.) drive filtering and display in guidance tools.

## Student Data

Student data (student side) looks like:

```ts
export interface Student {
  id: number;
  grade: number;
  meetingDate: string | null;
  status: "Completed" | "Finalized" | "In Progress";
  description: string;
  dueDate: string;
}
```

Guidance sees an expanded student model:

```ts
export interface GuidanceStudent {
  id: number;
  grade: number;
  meetingDate: string | null;
  description: string;
  dueDate: string;
  name: string;
  email: string;
  status: "Completed" | "Finalized" | "In Progress" | "Not Started";
  enl: boolean;
  transfer: boolean;
  team: boolean;
  regents: boolean;
  ib: boolean;
}
```

Flag booleans used on guidance side:

- `transfer`: transfer student
- `enl`: ENL student
- `regents`: missing-regents indicator
- `team`: three-season athlete
- `ib`: IB program indicator

## Related supporting interfaces

Meetings:

```ts
export interface Meeting {
  id: number;
  name: string;
  date: Date;
  memo: string;
  grade: number;
  email: string;
  student: string;
  studentId: number;
  period: number;
}
```

Statistics:

```ts
export interface Stats {
  year: number;
  courses: CourseStat[];
}

export interface CourseStat {
  course: Course;
  picks: number;
  ranks: { [key: number]: number };
}
```