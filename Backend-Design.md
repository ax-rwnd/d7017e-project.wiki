* The backend will manage
    * Authentication and authorization through CAS
    * Code samples from users that are coupled with tests from DB
    * Tests are coupled with assignments
    * Gamification platform
* Backend communicates with tester and frontend

# API endpoints
HTTP requests sent to these endpoints will return a JSON-encoded HTTP response.
<!--
## /submissions
A submission is user submitted code, which is related to a user and an assignment.
### GET: /submissions
    Auth: CAS
    Usage: Get all submissions from database.
    TODO: Do we really need this?
-->

## /courses
### GET: /courses/{course_id}/users
    Auth: CAS
    Usage: Get all users taking the specified course
### GET: /courses/{course_id}/submissions
    Auth: CAS
    Usage: Get all submissions related to a course
### POST: /courses/{course_id}/submissions
    Auth: CAS
    Usage: Post a submission to database and return its id
    TODO: Define POST parameters required
### GET: /courses/{course_id}/submissions/{submission_id}
    Auth: CAS
    Usage: Get a specific submission from a course
### GET: /courses/{course_id}/tests/
    Auth: CAS
    Usage: Gets all tests related to a course
### GET: /courses/{course_id}/tests/{test_id}
    Auth: CAS
    Usage: Gets a specific test
## /users
A user of the system
### GET: /users?ids={ids}
    Auth: CAS
    Usage: Get all specified users in ids.
    Query Params: ids: A comma-separated list of the User IDs.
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
### GET: /users/{user_id}/submissions
    Auth: CAS
    Usage: Get all submissions of a specified user
    TODO: Do we really need this?
### GET: /users/{user_id}/courses
    Auth: CAS
    Usage: Get all courses that the user is taking
### POST: /users/{user_id}/courses
    Auth: CAS
    Usage: Register a user for a new course
    TODO: Define POST parameters required
### GET: /users/{user_id}/courses/{course_id}/submissions
    Auth: CAS
    Usage: Get all submissions of a specified user from a specified course
## /test
User code posted to this endpoint will be sent to the Tester server for testing.
### POST: /test
    Auth: CAS
    Usage: Post code to test server and return result
    Content-Type: application/json
    Data Params: lang [string], code [string], test_id [string]
Example request:
```
{
    'lang':'python3',
    'code':'print("hello world")',
    'test_id':'2hausd7217308dh8xz98'
}
```
Example response:
```
{
    'results': [
        {'id':0, 'time': 45, 'ok': true},
        ...
    ]
}
```