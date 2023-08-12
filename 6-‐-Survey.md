This page goes over how surveys are displayed, how answer survey objects (where students' answers are saved) are created, and how survey answers are saved. It will also go over the components making up a survey.

* [How Surveys Work](#survey-breakdown)
   - [Matching Questions to Answers](#matching-questions-to-answers)
   - [Answers: Creating and Saving](#answers-creating-and-saving)
   - [Exit Reminder](#exit-reminder)
* [Components](#components)
   - [General Question Component](#surveygeneralvue)
   - [Boolean Question Component](#surveybooleanvue)
   - [Checkbox Question Component](#surveycheckboxvue)
   - [Drag and Drop Component](#surveydraggablevue)
   - [Closed Final Rank Component](#closedfinalrankvue)
   - [Closed Rank Component](#closedrankvue)
   - [Page Scroll Component](#scrollpagevue)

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

`SurveyGeneral.vue`
```typescript
let index: number = surveyStore.currentResponse.findIndex(
  (x) => x.id == props.question?.id
);

if (index < 0) {
    const questionAnswer = {
      id: props.question.id,
      question: props.question.question,
      answer: "",
    };
    surveyStore.currentResponse.push(questionAnswer);

    index = surveyStore.currentResponse.findIndex(
      (x) => x.id == props.question?.id
    );
}
```

`SurveyCheckbox.vue`
```typescript
let index: number = surveyStore.currentResponse.findIndex((x) => x.id == props.question?.id); 

if (index < 0) {
  const questionAnswer = {
    id: props.question?.id,
    question: props.question?.question,
    answer: {
      courses: [], 
      preference: []
    },
  };
  surveyStore.currentResponse.push(questionAnswer);

  index = surveyStore.currentResponse.findIndex(
    (x) => x.id == props.question?.id
  );
}
```
Essentially, for each question, we check if its corresponding answer object exists. If it doesn't, then we create one and save it to surveyStore's `currentResponse` field (refresher, this is where we save the student's new survey answers). As you may have noticed, the answers to checkbox questions are different than the answers to general and boolean questions. General and boolean questions have their answers saved as a string, while checkbox answers are saved in an object. 

And that's how answer objects are created. Any time a student encounters a question they haven't seen before, it'll create a new answer object. By creating answer objects this way, we can accommodate for any new survey questions.

The way we detect when the user changes their answers is through v-model. V-model makes it easy for us to update the students answer, as it automatically updates the answers to whatever the student write (and also allowing us to easily display answers too). We v-model to the question's corresponding answer object in the surveyStore's `currentResponse` field. When the student is ready to save or submit, we just call the surveyStore's function for that.

### Exit Reminder
As you might have noticed, when trying to exit the survey without saving, the page asks you for confirmation to leave the page. On each survey page, we have implemented this. We use a watcher to detect changes to the survey answer. When the answer changes, we add an event listener for beforeunload.  This essentially looks for when the user exits the tab or tries to refresh, and when the user does attempt to do this, it will warn them. 

However, this doesn't route changes or navigating to previous pages. That's why we also use onBeforeRouteLeave. When the user attempts to leave the route, we ask them for confirmation. 

## Components
### SurveyGeneral.vue
Questions with the `questionType` of 'GENERAL' is displayed using this component.

This component is used to display input text box questions. It has two props: `question` and `isDisabled`. `question` contains data on the question to be displayed and `isDisabled` is to tell the component whether or not we should disable the input box (when survey is locked). 

### SurveyBoolean.vue
Questions with the `questionType` of 'BOOLEAN' is displayed using this component. 

This component is used to display yes or no questions. It has two props: `question` and `isDisabled`. `question` contains data on the question to be displayed and `isDisabled` is to tell the component whether or not we should disable the input box (when survey is locked). 

When displaying boolean questions, we also pay attention to two more fields on the question object: `status` and `className`. As you know, many boolean questions are for the student's interest in a certain class. We want these classes to appear in the final preference ranking and we do so with the help of these two fields. As a refresher for the Data Structures page, the question's `status` can either be 'STANDARD', 'CLASS', or 'OPTIONAL'. For boolean questions, we only care for if the question is a 'CLASS' or 'STANDARD' status. 

If the boolean question has a `STANDARD` status, we don't need to take any farther action.

If the question has a 'CLASS' status, this means that the question refers to a class. The class that the question refers to is named in the `className` field. When the user answers yes to these questions, we take the class name in the `className` field and append it to the final ranking list. Note that the `className` field should only be filled in when the question status is `CLASS`. 

The blob of code at the bottom of the file (in the watcher) is used to add or remove the class from the final rankings. More on the ranking process will be explained in the SurveyCheckbox section. 

### SurveyCheckbox.vue
Questions with a `questionType` that is not 'GENERAL' or 'BOOLEAN' (meaning it has a subject question type) is displayed using this component. 

This component is used to display questions where the student gets to pick which classes they are interested in. Each of these questions are subject specific. It has two props: `question`, `choices`, and `color`. `question` contains data on the question to be displayed, `choices` is an array of the class choices for the question (filtered by the question type from the `coursedAvailable` field), and `color` is to determine the color of the drag and drop component (blue for student, green for guidance).

When displaying checkbox questions, we need to pay attention the question's `status` field. If the question has a status of `OPTIONAL`, this means the student should be given the choice to not choose any courses form the list (ex/ for tech class questions). For optional checkbox questions, we add an extra option of 'Not Interested'. When this button is chosen, we call the function `toggleInterest`. If the user chose that they are not interested, then we remove any classes they previously chosen (and remove them from rankings too, of course). We also disable the options for courses. If the user unchecks the not interested button (indicating they are interested in take the classes), then we simply remove the disable field on the other options and allow the question to function as it normally would.

How do we update the user's answers and set up rankings?

When adding a newly chosen course to the ranking list, we simply assign a rank that is at the bottom of the list. When removing a course, we first remove the course's rank object from the preferences array. Then, we order every course in the array from highest ranking (being 1) to lowest ranking and reassign ranks according to their index (0 index means rank 1, etc). 

How students get to rearrange rankings is discussed in the SurveyDraggable section.

### SurveyDraggable.vue
This component is used to display course rankings and allows students to edit this ranking. It can be found accompanying each checkbox question and also at the end of the survey for the final preference ranking. 

This component has three props: `courses`, `index`, and `color`. `courses` is the array of rankings (aka the preference field of checkbox answers). `index` is the index of the displayed question in the survey object (this index will be needed later to save the updated ranks). `color` determines the color of the drag and drop components (green for guidance, blue for student).

To display each course in the drag and drop, we first need to find out the number of courses there are first. We accomplish this by finding the length of the prop `courses`. We then create a div for the number of courses there are and assign each div to a number (for ex/ if there are 3 classes, create 3 divs with id 1, id 2, and id 3). Then, we simply go through the courses list and match up each ranked course to its corresponding div (rank 1's name is displayed in the div with id 1, etc etc). 

When dragging and dropping, the way we find the original ranking and the new ranking for the selected classes is through these div's ids as well. Updating the selected course's ranking is simple: give it the new rank where it was dropped. If the ranked 3rd class was dropped on the div with id 1, give the class a rank of 1. As for the rest of the courses in the array, updating their ranks would be simple math:

If the selected class's rank is being increased (ex/ rank 6 to rank 2), any class that has a ranking between the selected class's old and new ranks should have their ranks lowered by 1. When I say lower by 1, I really mean adding 1 to the rank because look: _lowering_ the rank from 3 to 4, is essentially adding 1 to 3, making it 4. The course that was originally ranked the selected class's new rank will also have its rank lowered by one. 

So essentially, when increasing a selected course's rank, any course with ranks > the old rank and <= the new rank will have their ranks lowered by one. 

**Here's an example:**  
* We move AP Comp Sci from rank 6 to rank 2. (increase in rank)  
* AP Comp Sci's rank is now 2.  
* The OG rank 2 gets pushed down to rank 3.  
* OG rank 3 gets pushed down a rank as well due to this...  
* And it keeps going until the now vacant rank 6 (cuz AP Comp got promoted and left this lower ranking) is filled in with the OG rank 5. OG rank 5 now has a rank of 6.    
* The change of rankings stops here. Any courses after rank 6 and before rank 2 is not affected.   

Decreasing the selected class's rank works similarly. When increasing a course's rank, any course with ranks < the old rank and >= the new rank will have their ranks increased by one (aka subtracting 1 from their OG ranks). 

**Here's an example:**  
* We move Adv CAD from rank 3 to 6. (decrease in rank)  
* Adv CAD's rank is now 6.  
* The OG rank 6 gets pushed up to rank 5.  
* The OG rank 5 gets crowded out and gets pushed to rank 4...  
* And it keeps going until the now vacant rank 3 (cuz Adv CAD got demoted and left this higher ranking) is filled in with the OG rank 4. OG rank 4 now has a rank of 3.   
* The change of rankings stops here. Any courses before rank 3 and after rank 6 is not affected.   

### closedFinalRank.vue
This is to display the final rankings when surveys are closed. It simply lists out the rankings instead of drag and drop.

### closedRank.vue
This is to display course rankings when surveys are closed. It simply lists out the rankings instead of drag and drop.

### ScrollPage.vue
This component allows the user to scroll to the top or bottom of the page. When the user is at the top of page, only the bottom button would appear. If the page is on the bottom, only the top button would appear. 