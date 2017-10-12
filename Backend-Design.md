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
    Usage: Get all submissions from database
### POST: /courses/{course_id}/submissions
    Auth: CAS
    Usage: Post a submission to database and return its id
### GET: /courses/{course_id}/submissions
    Auth: CAS
    Usage: Get all submissions related to a course
### GET: /courses/{course_id}/submissions/{submission_id}
## /users
A user of the system
### GET: /users/{user_id}
    Auth: CAS
    Usage: Get a specific user
### DELETE: /users/{user_id}
    Auth: CAS
    Usage: Delete a specific user
### POST: /users/register
    Auth: CAS
    Usage: Create a user
    TODO: Define POST parameters required
### GET: /users/{user_id}
## /test
User code posted to this endpoint will be sent to the test server for testing.
### POST: /test
    Post code to test server and return result