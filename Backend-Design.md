* The backend will manage
    * Authentication and athorization throgh CAS
    * Code samples from users that are coupled with tests from DB
    * Tests are coupled with assignments
    * Gamification platform
* Backend communicates with tester and frontend

# API endpoints
## /submission
A submission is user submitted code, which is related to a user and an assignment.
### GET: /submission
    Get all submissions from database
### POST: /submission
    Post a submission to database and return its id
### GET: /submision/\<course>
    Get all submission related to "course" from database
### GET: /submission/\<course>/\<id>
    Get submission from "course" with id "id"
## /test
User code posted to this endpoint will be sent to the test server for testing.
### POST: /test
    Post code to test server and return result