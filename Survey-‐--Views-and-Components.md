* [Views](#views)
* [Components](#components)

# Views
## ClosedSurvey.vue
This page uses vue's composition API. This page is only accessible to a student when the deadline to complete the survey has passed. This is done by changing all links to Survey.vue to ClosedSurvey.vue when the userStore.data.survey.dueDate value is greater than that of the current Date() value. Many of the components are reused versions of the active survey components. The list of used components are surveyBoolean, surveyGeneral, closedRank, and closedFinalRank. The other imported parts are useUserStore and useSurveyStore from the stores folder, surveyQuestion and surveyAnswer from the types/interface folder, and ref and Ref from vue. 
# Components