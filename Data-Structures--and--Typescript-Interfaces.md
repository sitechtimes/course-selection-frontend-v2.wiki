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

## Detailed Breakdown
Reviewing Typescript interfaces used in the project is a good way to see what data each object property holds.

### Survey Data
A survey object has the following properties:
```
interface survey {
    dueDate: string
    grade: grade
    question: surveyQuestion[]
}
```
A survey object is composed of a due date (day time string), a grade level (`FRESHMAN`, `SOPHOMORE`, `JUNIOR`, or `SENIOR`), and an array of survey questions. 

A single survey question looks like this:
```
interface surveyQuestion {
    question: string
    questionType: question_type
    id: string
    status: question_status
    className: string
}
```
Each question has a `questionType` field, which is limited to the following options: 'GENERAL', 'BOOLEAN', 'MATH', 'ENGLISH', 'LANG', 'SS', 'TECH', 'PE', 'CAREER', 'SCIENCE', 'ARTS', and 'OTHER'.

A question's question type determines how it is displayed: either as a textbox input, yes or no, or checkbox question. `GENERAL` typed questions are show as input box questions, `BOOLEAN` as yes or no, and subject typed questions (`MATH`, `ENGLISH`, etc) are shown as checkbox questions. For more specific details on how `questionType` comes into play, visit the wiki page on checkbox questions.

Each question also has a `status` and a `className` field. The `status` field is used to indicate if the question has a special status, such as being optional or if the question refers to a specific class. The `className` field should only be filled out when the question's status is set to "refers to a specifc class". The reason for this will be further explained on the wiki page on boolean questions.

### Answered Survey Data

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