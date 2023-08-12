This page goes over the main features of the project's guidance counselor end. The components that make up each component is also discussed.

* [Student List](student-list)
   - [Student Table](student-table)
      - Flagging Modal
   - [Search Bar](search-bar)
   - [Sort Button](sort-button)
   - [View All Students Button](view-all-students-button)
   - [Pagination](pagination)
* [Guidance Survey Page](guidance-survey-page)
* [Calendar](calendar)
   - [Calendar Component](calendar-component)
   - [Create Events Modal](create-events-modal)
* [Statistics](statistics)

## Student List
This is the page where guidance counselors view their students (or all students).

This view contains a computed value of `newstudents`, which determines what student are shown. Note that this array changes when the search bar or sort button is used, thereby updating the students in the table.

### Student Table
This component is used to display student data and has a prop, `newstudents`. `newstudents` is an array of students that should be shown on the table. This array is updated and passed in through the student list view. Any time the guidance counselor searches for a specific student or uses sort, this array updates.

The table uses v-for to display every student in the array and displays first name, last name, email, survey status, and flags. It also allows guidance counselors to select a student to view their survey. 

The flagging column shows different colors for each flag a student has. In order to add a flag, hover over the specific student's flag column and press the plus button. We set the variable `setFlagModal` to the student's email so we know what information to pass into the flag modal component.

**Flagging Modal**
The flag modal component has a drop down menu to allow guidance counselors to pick a specific flag to add to a student. Once chosen, the flag and student's email will be sent as arguments into the addFlag function in the user store. This will update the student's flags.

### Search Bar
As stated before, using the search bar updates the `newstudents` array passed into the student table. The way the search bar updates this list is that the computed value of `newstudents` refers to the search input value and checks if this value is in the student's names or email. If it is, then the student will be filtered into a new `newstudents` array. This array will then be displayed.

### Sort Button
The sort button works to bring the requested sort students to the foremost of the array. The sort feature does not remove or add any students to the `newstudents` array, it simply rearranges it so that the sorted students will simply appear on the top of the list. 

### View All Students Button
This button allows guidance counselors to view students that are not their own. As you may have noticed, the `newstudents` computed value is computed from the guidance store field `currentlyViewing`. 

```typescript
const newStudents = computed(() => {
  viewAll.value;
  return guidanceStore.currentlyViewing.filter( // filtered from guidance store currently viewing
    (student: studentGuidance) =>
      (student.user.firstName + " " + student.user.lastName)
        .toLowerCase()
        .indexOf(input.value.toLowerCase()) != -1 ||
      student.user.email.indexOf(input.value) != -1
  );
});
```   

And a watcher to change what data the `currentlyViewing` field holds.
```typescript
watch(
  () => viewAll.value,
  (newResponse) => {
    if (viewAll.value === true) {
      guidanceStore.currentlyViewing = allStudents;
    }
    if (viewAll.value === false) {
      guidanceStore.currentlyViewing = guidanceStore.guidance.students;
    }

    updatePage(1); // reset to page when toggling view all button
  }
);
```

When selecting or deselecting to view all students, this `currentlyViewing` array changes the students it contains (either to only the guidance's students or to all students). This effectively changes the student data computed for the `newstudents` variable, as it is changing the pool of students it can refer to. 

### Pagination
Pagination was created using slice. We slice the `newstudents` array before passing it into the student table, effectively reducing the amount of students displayed each time. When pressing the next or previous buttons, we simply change the indexes for slice. 

Guidance counselors are also able to click specific page numbers if they wish. The way the students are updates is based on simple math, which can be viewed in the function `updatePage`.

```typescript
const updatePage = (pageNumber: number) => {
  x.value = pageNumber * pageCapacity - pageCapacity;
  y.value = pageNumber * pageCapacity;
  currentPage.value = pageNumber;
};
```
Note that pageNumber is the max number of pages (found by dividing the total number of students by the number of students per page, rounded up). pageCapacity is the number of students per page. 

The number of the students per page can be easily change by changing the pageCapacity variable.

## Guidance Survey Page
When a guidance counselor picks a student on the student table, the survey store is set up (setting up happens in the student table component). Then, it redirects to the survey page. The route will include the student's email without the @nycstudents.net part. We set the variable `viewedStudent` to the student we're currently viewing through the use of their email in the route name. This page works just like the review survey page for students. For detailed information on how survey pages work, view the wiki page on surveys. 

As you might have noticed, here are are guards against the guidance counselor exiting without saving.
## Calendar
Coming soon :)
### Calendar Component
### Create Events Modal

## Statistics

The analytics side of guidance uses the plugin vue-chartjs.