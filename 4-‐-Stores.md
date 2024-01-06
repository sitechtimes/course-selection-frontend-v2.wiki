This page goes over the functions and data that each store contains. For more information on the structure and fields of the data saved, view the page on data structures.

**Options syntax should be used for writing stores, as setup does not support the $reset method**

* [User Store](#user-store)
   * [State](#state)
   * [Actions](#actions)
* [Student Store](#student-store)
   * [State](#state-1)
* [Guidance Store](#guidance-store)
   * [State](#state-2)
* [Survey Store](#survey-store)
   * [State](#state-3)
   * [Actions](#actions-1)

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
Students receive data for their grade's survey, their answers (if they've already started the survey), and their own student information. The data is saved to their respective fields in the student store state. Afterwards, we check if the student's survey is still open for editing. Circumstances where it would not be open would be when the survey's due data has passed, or if the student's guidance counselor chooses to lock it.

We save the availability status of the survey in the survey store state under of the field of `open`. This field, as you will see in the section on the survey store, is a boolean: true for when the survey is opened, false for when is not. We check if the student's answered survey has a status of 'FINALIZED' (which means their guidance counselor has looked it over and deemed it final) and set `open` to false if it is. If it is not, we move on and check for if the due date as passed and set `open` accordingly. 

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
The student store takes the shape of the following interface:
```typescript
interface studentUser {
    answeredSurvey: answeredSurvey[]
    student: studentData
    survey: survey
    user: userData
}
```

# Guidance Store
## State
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
When a guidance counselor logs in, data on surveys, survey answers, and students are saved here in the guidance store. The `guidance` field has data for the guidance counselor's students, while `allStudents` hold data for all students, regardless of which guidance counselor they are assigned to. The names for the rest of the fields explain for what kind of data they hold.

You should note that guidance data is more nested (due to edges and nodes) than student data, specifically for fields `allAnsweredSurveys`, `allStudents`, and `allSurveys`. For instance, the `allAnsweredSurveys` field may look like this:
```javascript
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
```

# Survey Store
## State
The survey store takes the shape of the following interface:
```typescript
interface surveyStore {
    currentAnsweredSurvey: answeredSurvey
    currentResponse: surveyAnswer[]
    currentSurvey: survey
    loading: boolean
    open: boolean
    submit: boolean
    missingAnswers: string[]
}
```
The survey store state is initially empty and will only be filled in once the user begins a survey. 

The `currentResponse` field is used to store the survey answers from the current session. Any changes made to the survey answers by the user will be saved here. The `currentAnsweredSurvey` and `currentSurvey` fields are used to store the answered survey object and the survey, respectively, that the user is viewing. These fields are more helpful for guidance users, as they have multiple answered survey objects and different survey objects for each grade level.

The `loading` field is used to indicate if any survey store actions are still running. 

The `open` field indicated whether or not the survey is still available for a student to edit or not.

The `submit` field indicates whether or not the survey has recently been submitted (this is used to urge the post-submission banner the appear).

The `missingAnswers` field is used to indicate which questions still need to be filled in when the user attempts to submit an incomplete survey. 

## Actions
### saveSurvey()
As its name states, this function is used to update the user's answers to their survey. 
```javascript
async saveSurvey(status: status, grade: String) {
      const userStore = useUserStore();
      const email = this.currentAnsweredSurvey.email;
      const answers = this.currentResponse;
      const jsonString = JSON.stringify(answers);

      await axios
        .post(
          `${import.meta.env.VITE_URL}/graphql/`,
          {
            query: `mutation updateSurvey($email: String, $answers: JSONString, $status: String, $grade: String) {
                updateSurvey(email: $email, answers: $answers, status: $status, grade: $grade) {
                    survey {
                        id
                        answers
                        status
                    }
                }
            }`,
            variables: {
              email: email,
              answers: jsonString,
              status: status,
              grade: grade,
            },
          },
          {
            headers: {
              "Content-Type": "application/json",
              Authorization: `Bearer ${userStore.access_token}`,
            },
          }
        )
        .then((res) => {
          const studentStore = useStudentStore()
          const guidanceStore = useGuidanceStore()
          if (userStore.userType === "student") {
            studentStore.answeredSurvey[0].answers = jsonString;
            studentStore.answeredSurvey[0].status = status;
          } else if (userStore.userType === "guidance") {
            let survey = guidanceStore.allAnsweredSurveys.edges.filter(x => x.node.email === this.currentAnsweredSurvey.email && x.node.grade === this.currentAnsweredSurvey.grade)
            let studentIndex = guidanceStore.allAnsweredSurveys.edges.indexOf(survey[0])
            guidanceStore.allAnsweredSurveys.edges[studentIndex].node.answers = jsonString;
            guidanceStore.allAnsweredSurveys.edges[studentIndex].node.status = status;
          } 
          if(status === 'COMPLETE') {
            this.submit = true
            setTimeout(() => {
              this.submit = false
            }, 1500)
          }
        });
    },
```
This function takes in two arguments: status and grade. As you may already know from the Data Structures page, a answered survey object contains a field `status`, which indicates its status of completion. Here, we pass in 'INCOMPLETE' for status if the user is simply saving or 'COMPLETE' if the user is submitting their survey. For guidance counselors, when they submit a student's survey, the passed in status is 'FINALIZED', showing that the guidance counselor has looked it over.

The second parameter, grade, is for backend purposes. A student may have multiple answered surveys that accumulate through each grade level. Passing in a grade level insures that the survey answers are saved to the correct answered survey object. 

As mentioned in the Data Structures page, answers for surveys are saved as a JSON string in the backend, so we have to stringify the `currentResponse` field. Remember, the `currentResponse` field is used to hold most recent changes made to survey answers. The last piece of information the backend needs to update the survey answers is the email of the student to whom the survey answers belong to. This information is taken from the survey store's `currentAnsweredSurvey` field. 

Once the request is made to the backend, we save the new answer and survey status in the frontend as well. If the survey had been submitted (not just saved), then we change the `submit` field to true to trigger a banner to appear (to let the user know the survey has been submitted successfully).

### startSurvey()
When a user begins their survey, we need to create a answered survey object for them to store their answers. 
```javascript
async startSurvey(email: string, grade: grade) {
      const userStore = useUserStore();
      const answers: Array<object> = [];
      const allChosen = {
        id: "allChosenCourses",
        answer: {
          courses: [],
          preference: [],
        }
      };

      const noteToGuidance = {
        id: "noteToGuidance",
        answer: "",
      };

      const guidanceFinalNote = {
        id: "guidanceFinalNote",
        answer: "",
      };

      answers.push(noteToGuidance, allChosen, guidanceFinalNote);
      const jsonString = JSON.stringify(answers);
      await axios
        .post(
          `${import.meta.env.VITE_URL}/graphql/`,
          {
            query: `mutation updateSurvey($email: String, $answers: JSONString, $grade: String) {
              newSurvey(email: $email, answers: $answers, grade: $grade) {
                  survey {
                      id
                      email
                      answers
                      status
                      grade
                  }
              }
          }`,
            variables: {
              email: email,
              answers: jsonString,
              grade: grade,
            },
          },
          {
            headers: {
              "Content-Type": "application/json",
              Authorization: `Bearer ${userStore.access_token}`,
            },
          }
        )
        .then((res) => {
          const studentStore = useStudentStore()
          const guidanceStore = useGuidanceStore()
          if (userStore.userType === "student") {
            studentStore.answeredSurvey[0] = res.data.data.newSurvey.survey;
          } else if (userStore.userType === "guidance") {
            const newStudentSurvey = {
              node: res.data.data.newSurvey.survey,
            };
            guidanceStore.allAnsweredSurveys.edges.push(newStudentSurvey);
          }
        });
    },
```
As mentioned in the Data Structures page, an answered survey object consists of `email`, `status`, `grade`, and `answers` fields. The `answers` field is an array where the actual answers to the survey us stored. Each question's answer is saved in its own individual object. When creating answeredSurvey objects, we want to first create answer objects for questions that are not actually part of the survey (ex/ the question on if the student wishes to leave their counselor a note). As seen above, we create three of such objects, one for the final preference question (rank all chosen classes), the note to guidance question, and the question for guidance counselors to leave a note for themselves. We give each of these objects a recognizable ID so we can easily find them in the array in the future. 

After we gather all the necessary information to create a survey (student's email, grade level, and the answers array with the three freshly created answer objects mentioned above), the backend will create a new answered survey object for the student, which we then save in the frontend as well. 

### setSurvey()
This function is called whenever a survey is viewed. Its purpose is to set the survey store state with appropriate survey data to be referenced when displaying the survey to the user. 
```javascript
async setSurvey(email: string, grade: grade) {
      const userStore = useUserStore();
      const studentStore = useStudentStore();
      const guidanceStore = useGuidanceStore()
      this.loading = true;

      if (userStore.userType === "student") {
        if (studentStore.answeredSurvey[0] === undefined) {
          await this.startSurvey(email, grade);
        }

        this.currentAnsweredSurvey = studentStore.answeredSurvey[0];
        this.currentResponse = JSON.parse(
          studentStore.answeredSurvey[0].answers
        );

        this.loading = false;
      } else if (userStore.userType === "guidance") {
        let survey = guidanceStore.allAnsweredSurveys.edges.filter(x => x.node.email === email && x.node.grade === grade)
        let studentIndex = guidanceStore.allAnsweredSurveys.edges.indexOf(survey[0])

        if (studentIndex < 0) {
          await this.startSurvey(email, grade);
          survey = guidanceStore.allAnsweredSurveys.edges.filter(x => x.node.email === email && x.node.grade === grade)
          studentIndex = guidanceStore.allAnsweredSurveys.edges.indexOf(survey[0])
          
        }
        this.currentAnsweredSurvey = guidanceStore.allAnsweredSurveys.edges[studentIndex].node;
        this.currentResponse = JSON.parse(this.currentAnsweredSurvey.answers);

        this.loading = false;
      } 
}
``` 
First, this survey checks if the student has started the survey yet. If not, then the startSurvey() function is called. As guidance and student data are different, the methods of finding if the student started their survey is also different. For students, simply check if the `answeredSurvey` field in the student store is empty. For guidance counselors, find the index of the student's survey in the `allAnsweredSurveys` array. If this returns -1, it means that the student's answered survey object does not exist. Once a answered survey object is created for the student, the function begins to set the survey store state up. 

Survey answers are saved as a JSON string in the `answers` field of a answered survey object. We take this string and parse it into a JavaScript object. This object is saved to the `currentResponse` field to be edited when the user makes changes to the survey.

### checkAnswers()
This function checks if a survey is answered completely and ready for submission.
```javascript
async checkAnswers() {
      const check: Array<string> = []
      const userStore = useUserStore()

      this.currentSurvey.question.forEach((x: surveyQuestion) => {
        const answer: surveyStringAnswer| surveyAnswer | undefined = this.currentResponse.find(y => y.id === x.id)
        if(x.questionType === 'GENERAL' || x.questionType === 'BOOLEAN') {
          if(answer?.answer.trim()[0] === undefined) {
            check.push(x.id)
          } 
        } else {
          if(answer?.answer.courses.length === 0){
            check.push(x.id)
          }
        }
      })
      this.missingAnswers = check
      if(check.length === 0) {
        if(userStore.userType === "student") {
          await this.saveSurvey('COMPLETE', this.currentAnsweredSurvey.grade)
        } else if(userStore.userType === "guidance") {
          await this.saveSurvey('FINALIZED', this.currentAnsweredSurvey.grade)
        }
      } 
},
```
When the user pressed submit, we have to check if the survey is actually ready for submission. This function checks over every answer object in the answered survey object. If there are any answers that are still empty string, this indicates that the question has not been answered. The question with an empty answer object will have its ID added to the `missingAnswers` array in the survey store. Survey pages will access this survey to notify the user of which questions they still have to answer.

If there are no issues with blank answers, the survey goes through the submission process. 