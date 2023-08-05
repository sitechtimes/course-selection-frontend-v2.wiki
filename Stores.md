* [User Store](#user-store)
   * [State](#state)
   * [Actions](#actions)
* [Student Store](#student-store)
   * [State](#state-1)
   * [Actions](#actions-1)
* [Guidance Store](#guidance-store)
   * [State](#state-2)
   * [Actions](#actions-2)
* [Survey Store](#survey-store)
   * [State](#state-3)
   * [Actions](#actions-3)

# User Store
## State
The user store's state takes the shape of the following typescript interface:
```typescript
interface user {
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
The user's first name, last name, email, and such data are filled in upon logging in. For more information on the data-fetching calls, view the user store's actions in the next section.

The user store contains basic information on users. Data that is more user-type specific (guidance or student) is saved in either the student store or guidance store. Besides the user info fields, the loading field is used to indicate when calls are started and finished.

## Actions
The user store contains all functions that call for user data. 

When the user first logs in through Google OAuth, the user store's `GoogleLogin` function is called.
###  GoogleLogin()
```javascript
async GoogleLogin(res: any) {
      this.loading = true;

      await axios
        .post(`${import.meta.env.VITE_URL}/social-login/google/`, {
          access_token: res.access_token,
        })
        .then((response) => {
          this.access_token = response.data.access_token;
          this.refresh_token = response.data.refresh_token;
          this.email = response.data.user.email;
          this.first_name = response.data.user.first_name;
          this.last_name = response.data.user.last_name;
          this.isLoggedIn = true;
          console.log(this.first_name);
          this.getUserType();
        });
    },
```
This function fetches the user's basic information, which is then saved into the respective fields of the user store's state. The next function, `getUserType` is then fired off. 

### getUserType()
```javascript
async getUserType() {
      await axios
        .post(
          `${import.meta.env.VITE_URL}/graphql/`,
          {
            query: `query{
                            user{
                                isGuidance
                                isStudent
                            }
                        }`,
          },
          {
            headers: {
              "Content-Type": "application/json",
              Authorization: `Bearer ${this.access_token}`,
            },
          }
        )
        .then((res3: any) => {
          if (res3.data.data.user.isGuidance) {
            this.userType = "guidance";
          } else {
            this.userType = "student";
          }
          this.init(this.userType);
        });
    }
```
As its name states, this function gets the user's user type: either guidance or student. Once the user store's state is updated with this user type, the next function, `init`, is called with the user type passed in as an argument.

### init()
The `init` function is a big one. When called, it fetched the rest of the user's data depending on their user type. Students and guidance counselors do not get the same amount of data, so the first step of this function is to check for the user type.

If the logged in user is a guidance counselor: 
```javascript
await axios
.post(
  `${import.meta.env.VITE_URL}/graphql/`,
  {
    query: `query{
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

          }`,
  },
  {
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${this.access_token}`,
    },
  }
)
.then((res) => {
  const guidanceStore = useGuidanceStore()
  guidanceStore.allAnsweredSurveys = res.data.data.allAnsweredSurveys
  guidanceStore.allStudents = res.data.data.allStudents
  guidanceStore.allSurveys = res.data.data.allSurveys
  guidanceStore.guidance = res.data.data.guidance
  guidanceStore.user = res.data.data.user

  this.loading = false;
});
```
Guidance counselors receive data for all student's information, all year's surveys and every student's answers. This data is saved to their respective fields in the guidance store state. 

And, if the user is a student, the following is called:
```javascript
await axios
          .post(
            `${import.meta.env.VITE_URL}/graphql/`,
            {
              query: `query{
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
                        
                        }`,
            },
            {
              headers: {
                "Content-Type": "application/json",
                Authorization: `Bearer ${this.access_token}`,
              },
            }
          )
          .then((res: any) => {
            const studentStore = useStudentStore()
            studentStore.answeredSurvey = res.data.data.answeredSurvey
            studentStore.student = res.data.data.student
            studentStore.survey = res.data.data.survey
            studentStore.user = res.data.data.user

            const surveyStore = useSurveyStore() 
            const router = useRouter()

            if(studentStore.student.homeroom === "") {
              console.log("profile not updated")
            } else {
              const currentDate = new Date()
              const closeTime = studentStore.survey.dueDate.substring(0,10).split("-")

              if(studentStore.answeredSurvey.length !== 0 && studentStore.answeredSurvey[0].status === 'FINALIZED'){
                  surveyStore.open = false
              }
              
              if (Number(closeTime[0]) < currentDate.getFullYear()) {
                surveyStore.open = false
              } else if (Number(closeTime[0]) === currentDate.getFullYear()) {
                if (Number(closeTime[1]) < currentDate.getMonth() + 1) { // Get month starts at 0, not 1
                  surveyStore.open = false
                } else if (Number(closeTime[1]) === currentDate.getMonth() + 1) {
                  if (Number(closeTime[2]) < currentDate.getDate()) {
                    surveyStore.open = false
                  }
                }
              }
              surveyStore.currentSurvey = studentStore.survey
              }
              this.loading = false;              
          });
}
```
Students receive data for their grade's survey, their answers (if they've already started the survey), and their own student information. The data is saved to their respective fields in the student store state. Afterwards, we check if the student's survey is still open for editting. Circumstances where it would not be open would be when the survey's due data has passed, or if the student's guidance counselor chooses to lock it.

We save the availablilty status of the survey in the survey store state under of the field of `open`. This field, as you will see in the section on the survey store, is a boolean: true for when the survey is opened, false for when is not. We check if the student's answered survey has a status of 'FINALIZED' (which means their guidance counselor has looked it over and deemed it final) and set `open` to false if it is. If it is not, we move on and check for if the due date as passed and set `open` accordingly. 

### changeMeeting()
This function is used to call the backend to add or update a student's meeting with their guidance counselor. 
```javascript
async changeMeeting(email: string, newTime: string) {
      await axios
        .post(
          `${import.meta.env.VITE_URL}/graphql/`,
          {
            query: `mutation {
                            updateMeeting(email: "${email}", meeting:"${newTime}") {
                                student{
                                    meeting
                                }
                            }
                        }`,
          },
          {
            headers: {
              "Content-Type": "application/json",
              Authorization: `Bearer ${this.access_token}`,
            },
          }
        )
        .then((res) => {
          console.log("meeting changed");
        });
    },
```
Simply pass in the student's email and a data time string for when the meeting should occur. The meeting time and date will then be saved to the student's profile.

# Student Store
## State
## Actions

# Guidance Store
## State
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
interface guidanceData {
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

## Actions

# Survey Store
## State
## Actions