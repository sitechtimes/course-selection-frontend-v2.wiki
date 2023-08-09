This page goes over how surveys are displayed, how answer survey objects (where students' answers are saved) are created, and how survey answers are saved. It will also go over the components making up a survey.

* [How Surveys Work](#survey-breakdown)
* [Components](#components)

## Survey Breakdown
### Matching Questions to Answers
To properly display a survey, we need two things: the survey questions and the student's answers. 

As stated in the Data Structures page, the array of survey questions are stored in the `question` field of a survey object. Each question itself is an object, with the fields of `id`, `question`, `questionType`, `status`, and `className`. Answers, on the other hand, are stored in the `answers` field of an answered survey object. Each answer is also its own object, with the fields of `id`, `answer`, and sometimes `question`.

Once we have both questions and answers, we match each question to its corresponding answer object through the use of IDs. As you may have noticed, both question and answer objects have the field `id`. Corresponding questions and answers share the same id, making it easy for us to pair them together. When displaying a question, we simply go through the answers array in search for the correct id.

### Answers: Creating and Saving
As mentioned above, a student's answers are saved in `answers` field of the answered survey object. When exactly is this answered survey object made, and how is each answer itself being created and saved?

Answered survey objects are created when students start their survey. As a recap of the Data Structures page, an answered survey object contains the following fields: `email`, `grade`, `status`, and `answers`. As you would expect, answer objects are saved in the `answers` field. When creating answered survey objects for the student, we initially add in three answer objects: 

```typescript
const allChosen = {
    id: "allChosenCourses",
    answer: {
    courses: [],
    preference: [],
    }
}; // final, overall course rankings

const noteToGuidance = {
    id: "noteToGuidance",
    answer: "",
}; // student note to guidance

const guidanceFinalNote = {
    id: "guidanceFinalNote",
    answer: "",
}; // guidance note to themselves
```
We create these beforehand because these "answers" correspond to parts of the survey that isn't exactly a question in the survey. For instance, the actual survey does not include a question asking the student if they would like to leave a note for their guidance counselor. The first object created above is used to store answers for the final preference ranking, which is also not a question in a survey object (although an important section). For these extraneous questions, we have to manually create the answer objects.

How do answer objects for the rest of the survey get created then?

If you navigate to each major survey component (`SurveyGeneral.vue`, `SurveyBoolean.vue`, and `SurveyCheckbox.vue`), you'll notice that each of them have something like this:

`SurveyGeneral.vue`
```typescript
let index: number = surveyStore.currentResponse.findIndex(
  (x) => x.id == props.question.id
);

if (index < 0) {
    const questionAnswer = {
      id: props.question.id,
      question: props.question.question,
      answer: "",
    };

    surveyStore.currentResponse.push(questionAnswer);
    index = surveyStore.currentResponse.findIndex(
      (x) => x.id == props.question.id
    );
}
```
// survey current response
## Components
