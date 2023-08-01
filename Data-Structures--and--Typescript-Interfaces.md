This page goes over data structures with the help of [Typescript interfaces](https://www.typescriptlang.org/docs/handbook/2/objects.html).  

- [Brief Overview](#brief-overview)
- [Detailed Breakdown](#detailed-breakdown)
   - [Survey Data](#survey-object)
   - [Answered Survey Data](#answered-survey-object)
   - [Course Data](#course-object)
   - [Student Data](#student-object)
- [Stored Data](#stored-data)
   - [User Store](#user-store) 
   - [Guidance Store](#guidance-store)
   - [Student Store](#student-store)
   - [Survey Store](#survey-store)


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