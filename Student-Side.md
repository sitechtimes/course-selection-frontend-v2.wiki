* [Views](#views)
* [Components](#components)

# Views

# Components

## ClosedSurvey.vue
This page uses vue's composition API. This page is only accessible to a student when the deadline to complete the survey has passed. This is done by changing all links to ReviewSurvey.vue to ClosedSurvey.vue when the userStore.data.survey.dueDate value is greater than that of the current Date() value. The list of used components are surveyBoolean, surveyGeneral, closedRank, and closedFinalRank. The other imported parts are useUserStore and useSurveyStore from the stores folder, surveyQuestion and surveyAnswer from the types/interface folder, and ref and Ref from vue. It is similar to ReviewSurvey.vue, except there is no logic to change answers, an "isDisabled" prop is passed in all components that were not changed, and the final ranking is now a component. 
# Components
## ClosedSurvey
These components are all only used by the closed survey page.
### closedRank.vue
This component is similar to the surveyDraggable component, but the legend automatically says "Ranked {course name} course(s)", there is no userInput, and the HTML/CSS looks similar to survey general.
### closedFinalRank.vue
This component is the same thing as closedRank.vue but it has no legend.
