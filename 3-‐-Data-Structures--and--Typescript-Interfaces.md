This page goes over data structures with the help of [Typescript interfaces](https://www.typescriptlang.org/docs/handbook/2/objects.html).  

- [Brief Overview](#brief-overview)
- [Detailed Breakdown](#detailed-breakdown)
   - [Survey Data](#survey-data)
   - [Answered Survey Data](#answered-survey-data)
   - [Course Data](#course-data)
   - [Student Data](#student-data)

## Brief Overview
The api query made in the user store can be used as the basic outline of the data used in this project. It acts as a useful reference for properties each data object contain and what data you have to work with for different user types.

The general format of student data:
```

  user{
      firstName
      lastName
      email
  }
  student{
      homeroom
      grade
      coursesTaken{
          courseCode
      }
      coursesRequired{
          courseCode
      }
      coursesAvailable{
          courseCode
          subject
          name
      }
      meeting
  }
  survey{
      grade
      question{
          question
          questionType
          id
          status
          className
      }
      dueDate
  }
  answeredSurvey{
      email
      answers
      status
      grade
  }
  
```

The general format of guidance data:
```
  user{
      firstName
      lastName
      email
  }
  guidance{
      students{
          user{
              firstName
              lastName
              email
          }
          homeroom
          flag
          grade
          coursesTaken{
              courseCode
          }
          coursesRequired{
              courseCode
          }
          coursesAvailable{
              courseCode
              subject
              name
          }
          meeting
      }
  }
  allSurveys {
      edges{
          node{
              grade
              question{
                  question
                  questionType
                  id
                  status
                  className
              }
              dueDate
          }
      }
  }
  allAnsweredSurveys {
      edges{
          node{
              email
              answers
              status
              grade
          }
      }
  }
  allStudents {
    edges{
      node{
        user{
          firstName
          lastName
          email
        }
        homeroom
        flag
        grade
        coursesTaken{
          courseCode
        }
        coursesRequired{
          courseCode
        }
        coursesAvailable{
          courseCode
          subject
          name
        }
        meeting
      }
    }
  }                       
```
Note that some data for guidance counselors are more nested than that of student data (for instance, allSurveys for guidance counselors has edges and nodes).

## Detailed Breakdown
Reviewing Typescript interfaces used in the project is a good way to see the type of data for each object's properties.

### Survey Data
A survey object has the following properties:
```typescript
interface survey {
    dueDate: string
    grade: grade
    question: surveyQuestion[]
}
```
A survey object is composed of a due date (day time string), a grade level (`FRESHMAN`, `SOPHOMORE`, `JUNIOR`, or `SENIOR`), and an array of survey questions. 

A single survey question looks like this:
```typescript
interface surveyQuestion {
    question: string
    questionType: question_type
    id: string
    status: question_status
    className: string
}
```
Each question has a `questionType` field, which is limited to the following options: 'GENERAL', 'BOOLEAN', 'MATH', 'ENGLISH', 'LANG', 'SS', 'TECH', 'PE', 'CAREER', 'SCIENCE', 'ARTS', and 'OTHER'.

A question's question type determines how it is displayed in the survey page: either as a textbox input, yes or no, or checkbox question. `GENERAL` typed questions are shown as input box questions, `BOOLEAN` are shown as yes or no questions, and subject typed questions (`MATH`, `ENGLISH`, etc) are shown as checkbox questions.

Each question also has a `status` and a `className` field. The `status` field is used to indicate if the question has a special status, such as being an optional question or if the question itself refers to a specific class. The `className` field should only be filled out when the question's status is set to "refers to a specifc class". The reason for this will be further explained in the survey components (specifically, the boolean survey component section).

### Answered Survey Data
answeredSurvey objects are how we store a user's response to a survey. These are the object's fields:
```typescript
interface answeredSurvey {
    id?: string
    answers: string 
    email: string
    grade: grade
    status: status
}
```
The answeredSurvey object's `email` field is used to identify the student who the object belongs to. The `grade` field represents which grade level survey the answers correspond to. The `status` field represents how far the student or guidance counselor has completed the survey. Acceptable statuses include "COMPLETED", "INCOMPLETE", and "FINALIZED". When a survey has been "finalized", this means a guidance counselor has met with the student and reviewed the survey. 

The `answer` field is a JSON string. Answers are saved as a JSON string in the backend server, so when it comes to accessing the answers in the frontend, we just need to parse this string into a JavaScript array. 

When the `answer` field is parsed, it becomes an array populated with survey answer objects. Every survey question has its own corresponding answer object. An answer object has the following fields:

```typescript
interface surveyAnswer {
    id: string
    question?: string
    answer: checkboxAnswer | string
}
```
For survey answer objects, the `id` play an important role. Survey answer objects and their corresponding question object share the same `id`, making it easier to pair them together. 

As you may have noticed, there are two acceptable answer types: `checkboxAnswer` or a string. This is to accommodate all three question types (general, boolean, and subject-based aka checkbox). General (fill in the box) and boolean (yes or no) questions have their answers saved as a string. Checkbox questions have more complicated answers, as the chosen courses also need to be ranked.

A checkbox question's answers would look like this:
```typescript
interface checkboxAnswer {
    courses: string[]
    preference: preferences[]
}
```
The `courses` field is an array of strings, containing the name of the courses the student checked off for that question. The `preference` field is an array and saves data on how the student ranked their chosen classes. Each ranked course has its own object, containing the course's `name` and the `rank` the student assigned to it:

```typescript
interface preferences {
    rank: number
    name: string
}
```

### Course Data
A course object is composed of the following fields:
```typescript
interface course {
    courseCode: string
    subject: course_type
    name: string
}
```
`courseCode` is the course's unique identifier. The `subject` field are limited to 'MATH', 'ENGLISH', 'LANG', 'SS', 'TECH', 'PE', 'CAREER', 'SCIENCE', 'ARTS', and 'OTHER'. 

### Student Data
For students, their student data looks like this:
```typescript
interface studentData { 
    coursesAvailable: course[]
    coursesRequired: course[]
    coursesTaken: course[]
    grade: grade
    homeroom: string
    meeting: string | null
}
```
The `coursesAvailable`, `coursesRequired`, and `coursesTaken` fields are arrays of course objects. The `coursesAvailable` field holds the array of classes the student is qualified to take. The `grade` field indicates the student's grade level and is limited to 'FRESHMAN', 'SOPHOMORE', 'JUNIOR', and 'SENIOR'. The `homeroom` field only includes the first 2 digits of the student's homeroom and can be treated as their graduating year. The `meeting` field is saved as a date time string. 

Student data that guidance counselors get has slightly more data:
```typescript
interface studentGuidance extends studentData{ 
    user: userData
    flag: string
}
```

The `flag` field is a string. Students without flags will have an empty string, while those with flags will have them typed out separated by commas. Currently, there are only four flags: 'Transfer' for transfer students, 'ENL' for ENL students, 'Regents' for students missing regents, and 'Team' for students who are three season athletes.

Guidance counselors also get extra information about the student in the `user` field:
```typescript
interface userData {
    email: string
    firstName: string
    lastName: string
    isActive?: boolean
    isGuidance?: boolean
    isStudent?: boolean
}
```
Note that `isActive`, `isGuidance`, and `isStudent` are optional. These fields are not provided for guidance counselors. 

