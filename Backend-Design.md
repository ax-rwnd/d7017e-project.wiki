* The backend will manage
    * Authentication and authorization through CAS
    * Code samples from users that are coupled with tests from DB
    * Tests are coupled with assignments
    * Gamification platform
* Backend communicates with tester and frontend

# API endpoints
## /submissions
A submission is user submitted code, which is related to a user and an assignment.
### GET: /submissions
    Auth: CAS
    Returns: All submissions from database
### POST: /submissions

    Post a submission to database and return its id
### GET: /submissions/\<course>
    Get all submission related to "course" from database
### GET: /submissions/\<course>/\<id>
    Get submission from "course" with id "id"
## /users
A user of the system
### GET: /users
## /test
User code posted to this endpoint will be sent to the test server for testing.
### POST: /test
    Post code to test server and return result