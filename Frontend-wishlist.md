# A wishlist of calls from frontend to backend _WIP_
## Course
### Post course
Post body:

     {
        course_id: '0000000',
        name: 'Course name',
        code: 'Course code',
        course_info: 'Course info',
        rewards: ['progress', 'score', ...]
     }

The rewards are the gamification elements that are going to be used in this course.

### Get course for student
Get response:

     {
        name: 'Course name',
        code: 'Course code',
        course_info: 'Course info',
        rewards: {
                    progress: 10, 
                    score: 20, 
                    ...
                 }
     }


### Get courses for student
Get response:

     [
      {
        course_id: '0000000',
        name: 'Course name',
        code: 'Course code',
        course_info: 'Course info',
        rewards: {
                    progress: 10, 
                    score: 20, 
                    ...
                 }
      },
      ...
     ]

Not sure how much information should be returned by this call. The request to get one course might not be needed if we do this call when a logged in user enters the website and stores it in an angular service for as long as the page is alive.

## Assignment
### Post assignment
Post body:

     {
        assignment_id: '1111111',
        course_id: '0000000',
        name: 'Assignment name',
        text: 'Assignment text'
     }

### Post test
_Note: this is to store a test in the database, not the test post-request used in the demo_

If we only have one test per assignment this might as well be included in 'post assignment'.

Post body:

     {
        test_id: '2222222',
        assignment_id: '1111111',
        lang: 'Programming language'
        test: 'Test code',
        rewards: {
                    progress: 10,
                    score: 10,
                    ...
                 }
     }

### Get assignment for student
Get response:

     {
        name: 'Assignment name',
        text: 'Assignment text',
        rewards: [{score: 0}, ...]
     }

_Note: the progress reward is probably for the course and not the assignment_

### Submit assignment
Post body:

     {
        assignment_id: '1111111',
        code: 'Code to be tested'
     }

Response:

    {
      rewards: [{progress: 10}, {score: 20}, ...] 
    }

<!--
_--Old:--_
* spara/hämta assignment (kod)
* evaluate assignment (returnerar score för assignment)
* hämta user (ltu) (namn, email)
* hämta kurs (namn, kod, assignments, (progress för användaren?))
* 

Vi i frontend gruppen kommer att hålla detta dokument uppdaterat med features som vi vill ha.
-->