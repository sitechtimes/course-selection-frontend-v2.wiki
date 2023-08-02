This page goes over data structures with the help of [Typescript interfaces](https://www.typescriptlang.org/docs/handbook/2/objects.html).  

- [Brief Overview](#brief-overview)
- [Detailed Breakdown](#detailed-breakdown)
   - [Survey Data](#survey-data)
   - [Answered Survey Data](#answered-survey-data)
   - [Course Data](#course-data)
   - [Student Data](#student-data)
- [Stored Data](#stores)
   - [User Store](#user-store) 
   - [Guidance Store](#guidance-store)
   - [Student Store](#student-store)
   - [Survey Store](#survey-store)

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

### Student Data

## Stores
Each store has their own corresponding interface, which determines what shape the data saved there have to take.
### User Store
The user store's state takes the form of this interface:
```typescript
export interface user {
    first_name: string
    last_name: string
    email: string
    userType: account_type
    isLoggedIn: boolean
    access_token: string
    refresh_token: string
    loading: boolean
}
```

Data saved in the userStore may look like this:
```javascript
state: (): user => ({
    first_name: "John",
    last_name: "Smith",
    email: "johns123@hello.net",
    userType: "student",
    isLoggedIn: true,
    access_token: "1h2e3l4l5o6t7h8e9r0e",
    refresh_token: "1a2b2c3d3e34444",
    loading: false,
}),
```

### Guidance Store
The guidance store takes the shape of this interface:
```typescript
export interface guidanceData {
    allAnsweredSurveys: allAnsweredSurveys
    allStudents: allStudents
    allSurveys: allSurveys
    guidance: guidanceStudentData
    user: userData
}
```

Data saved in the guidance store may look like this:
```javascript
state: (): guidanceData => ({
        allAnsweredSurveys: {edges: [
           {node: {
              email: "janesmith@hello.net",
              grade: "SOPHOMORE",
              status: "INCOMPLETE",
              answers: "[{greetings:'hello, i\'m a JSON string that needs to be parsed'}]",
           },
           {node: {
              email: "ivysays@hello.net",
              grade: "FRESHMAN",
              status: "FINALIZED",
              answers: "[{hello: 'i\'m also a JSON string}]",
           }, ...
        ]},
        allStudents: {edges: []},
        allSurveys: {edges: []},
        guidance: {students: []},
        user: {email: "", firstName: "", lastName: ""},
}),
```