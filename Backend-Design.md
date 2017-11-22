## NOTE: This documentation is deprecated. The current documentation resides [here (within eduroam)](https://130.240.5.119:8000/docs/) and is being edited [here (more recently updated)](https://app.swaggerhub.com/apis/oribabky/gppz/1.0.0#/)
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

## /login 
### GET: /login/ltu?ticket={ticket}&service={service} &#10003;
    Auth: None
    Usage: Get a refresh token (expiry: 24h), that is used for the /login/token endpoint.
    Query Params: ticket: The ticket received from a successful login at https://weblogon.ltu.se/cas/login
                  service: The same service used to get the ticket

Example Response:
```
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU5ZjMzMjM2NDI0ZjBiMTNiNDIwOWI5MyIsImlhdCI6MTUwOTQ0Mjk1NSwiZXhwIjoxNTA5NDQzODU1fQ.eB2Yod5SQ3OASwPl2VFIUoPN7RzQX2DTrm1kchK4C24",
    "token_type": "Bearer",
    "access_expires_in": 900,
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU5ZjMzMjM2NDI0ZjBiMTNiNDIwOWI5MyIsImlhdCI6MTUwOTQ0Mjk1NSwiZXhwIjoxNTA5NTI5MzU1fQ.DZlVzyiI0oEXsTbNTTwWZQ95rl-NXRvBt15fDzTn1Qk",
    "refresh_expires_in": 86400
}
```
### GET: /login/accesstoken &#10003;
    Auth: Refresh Token
    Usage: Receive an api_key for use at all endpoints requiring JWT authentication.
Example Response:
```
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU5ZjMzMjM2NDI0ZjBiMTNiNDIwOWI5MyIsImlhdCI6MTUwOTQ0Mjk1NSwiZXhwIjoxNTA5NDQzODU1fQ.eB2Yod5SQ3OASwPl2VFIUoPN7RzQX2DTrm1kchK4C24",
    "token_type": "Bearer",
    "expires_in": 900,
    "refresh_token": 
}
```
## /tester
endpoints to communicate with Tester
### GET /tester/languages &#10003;
   Auth: Access Token
   Usage: Get all supported languages
Example response:
```
{
    "languages": [
        "python27",
        "python3",
        "java",
        "c"
    ]
}
```

## /courses
Database schema:
```
var courseSchema = new Schema({
    name: {type: String, required: true},
    description: {type: String, required: false},
    hidden: { type: Boolean, required: true },  //public or private course
    teachers: [{ type: Schema.Types.ObjectId, ref: 'User', required: false }],
    students: [{ type: Schema.Types.ObjectId, ref: 'User', required: false }],
    assignments: [{ type: Schema.Types.ObjectId, ref: 'Assignment', required: false }],
    features: [{ type: Schema.Types.ObjectId, ref: 'Features', required: true }]    //progress, badges etc.
});
```
### GET: /courses &#10003;
    Auth: Access Token
    Usage: Get all courses
### POST: /courses &#10003;
    Auth: Access Token
    Usage: Post a course to database and return its id
### GET: /courses/me &#10003;
    Auth: Access Token
    Usage: Get my courses
### GET: /courses/{course_id} &#10003;
    Auth: Access Token
    Usage: Get specific course
### PUT: /courses/{course_id} &#10003;
    Auth: Access Token
    Usage: Update specific course. Fields that can be updated are: course_code, name, description, hidden, autojoin, enabled_features. All fields are optional in the request body, and only provided fields will be updated.
    Example request:
    ```
    {
    "name": "New name", 
    "description": "New description", 
    "hidden": false,
    "enabled_features": {
        "badges": false,
        "progressbar": true
        }
    }
    ```
    Example response:
    ```
    {
    "ok": 1
    "nModofied": 1
    "n": 1
    }
    ```
### GET: /courses/{course_id}/students &#10003;
    Auth: Access Token
    Usage: Get all students taking the specified course
### GET: /courses/{course_id}/teachers &#10003;
    Auth: Access Token
    Usage: Get all teachers for the specified course
### GET: /courses/{course_id}/assignments &#10003;
    Auth: Access Token
    Usage: Get all assignments related to a course
### POST: /courses/{course_id}/assignments &#10003;
    Auth: Access Token
    Usage: Post a assignment to database and return its id
    TODO: Define POST parameters required
### GET: /courses/{course_id}/assignments/{assignment_id} &#10003;
    Auth: Access Token
    Usage: Get a specific assignment from a course
### PUT: /courses/{course_id}/assignments/{assignment_id}
    Auth: Access Token
    Usage: Update a specific assignment from a course
    TODO: Define POST parameters required
### GET: /courses/{course_id}/assignments/{assignment_id}/tests/
    Auth: Access Token
    Usage: Gets all tests related to an assignment
### POST: /courses/{course_id}/assignments/{assignment_id}/tests/ &#10003;
    Auth: Access Token
    Usage: Post a test for a specified assignment to the database
### GET: /courses/{course_id}/assignments/{assignment_id}/tests/{test_id} &#10003;
    Auth: Access Token
    Usage: Gets a specific test
### POST /courses/{course_id}/assignments/{assignment_id}/submit &#10003;
   Auth: Access Token
   Usage: Test a code submission by sending the code to Tester. User progress will also be updated in the database.

Example request:
```
{
    "user_id":"5a0082aa25b7552970832188", 
    "lang":"python3", 
    "code":"print('hello world')",
    "assignment_id": "59e47512d6bcdd1110d20f40"
}
```
Example response:
```
{
    "results": {
        "io": [
            {
                "id": "59f8a1401ac36c0762eb46ab",
                "ok": true,
                "stderr": "",
                "time": 43963401
            }
        ],
        "prepare": "",
        "code_size": 20,
        "optional_tests": [],
        "lint": "/tmp/tmp-21o8DmCUxNf5AN.tmp:1:21: W292 no newline at end of file\n"
    },
    "user_id": "5a0082aa25b7552970832188",
    "assignment_id": "59e47512d6bcdd1110d20f40",
    "course_id": "59f6f88b1ac36c0762eb46a9",
    "passed": true,
    "features": [
        {
            "badges": []
        },
        {
            "progress": {
                "total": 4,
                "completed": 0
            }
        }
    ]
}
```
### POST: /courses/:course_id/assignments/:assignment_id/save &#10003;
    Auth: Access Token
    Usage: Save a code draft, so the user can keep the code he already has written.
    Post params: code - The written code that you want to save.
                 lang - The programming language used.
Example Response:
```
{
    "_id": "5a047bf49a55cdc3ebda9e02",
    "assignment": "59e47512d6bcdd1110d20f15",
    "user": "5a01bc1f1ac36c0762eb46b8",
    "code": "print('I saved this code')",
    "lang": "python3"
}
```
### GET: /courses/:course_id/assignments/:assignment_id/draft &#10003;
    Auth: Access Token
    Usage: Retrieve the current draft for the assignment, will create and return a new draft if one doesn't exist.
Example Response:
```
{
    "_id": "5a047bf49a55cdc3ebda9e02",
    "assignment": "59e47512d6bcdd1110d20f15",
    "user": "5a01bc1f1ac36c0762eb46b8",
    "code": "print('I saved this code')",
    "lang": "python3"
}
```
### GET: /courses/:course_id/enabled_features &#10003;
   Auth: Access Token
   Usage: Get the enabled features for a specific course
## /users
A user of the system

Database schema:
```
var userSchema = new Schema({
	username: {type: String, required: true},
    email: {type: String, required: false},
    admin: {type: Boolean, required: true},
    courses: [{ type: Schema.Types.ObjectId, ref: 'Course', required: false}],
    providers: [{type: String, required: true}] //LTU, KTH etc.
});
```
### GET: /users/me &#10003;
    Auth: Access Token
    Usage: Get all information about yourself
### GET: /users?ids={ids} &#10003;
    Auth: Access Token
    Usage: Get all specified users in ids.
    Query Params: ids: A comma-separated list of the User IDs.
### GET: /users/{user_id} &#10003;
    Auth: Access Token
    Usage: Get a specific user
### DELETE: /users/{user_id} &#10003;
    Auth: Admin Access Token
    Usage: Delete a specific user
### POST: /users/register
    Auth: Access Token
    Usage: Create a user
    TODO: Define POST parameters required
### GET: /users/{user_id}/submissions
    Auth: Access Token
    Usage: Get all submissions of a specified user
    TODO: Do we really need this?
### GET: /users/{user_id}/courses &#10003;
    Auth: Access Token
    Usage: Get all courses that the user is taking
### POST: /users/{user_id}/courses
    Auth: Access Token
    Usage: Register a user for a new course
    TODO: Define POST parameters required
### GET: /users/{user_id}/courses/{course_id}/submissions
    Auth: Access Token
    Usage: Get all submissions of a specified user from a specified course
## /features/badge
A general gamification badge.

Database schema:
```
var badgeSchema = new Schema({
    icon: {type: String, required: true},   //path to an icon image file
    title: {type: String, required: true},
    description: {type: String, required: true}
});
```
### POST: /features/badge &#10003;
    Auth: Access Token
    Usage: Save a badge in the database
    Content-Type: application/json
    Data Params: icon [string], title [string], description [string]
Example input:
```
{
    'icon':'static/icons/badge1.png', 
    'title':'Possimipible task', 
    'description':'A mighty badge!'    
}
```
### GET: /features/badge/{badge_id} &#10003;
    Auth: Access Token
    Usage: Get a specific badge
### PUT: /features/badge/{badge_id} &#10003;
    Auth: Access Token
    Usage: Update a badge in the database
    Data Params: icon [string], title [string], description [string]

## /features/coursebadge
a course-specific badge. Needs reference to a course, badge and goals that "unlocks" it.

Database schema:
```
var courseBadgeSchema = new Schema({
    course_id: { type: Schema.Types.ObjectId, ref: 'Course', required: true},  
    badge_id: { type: Schema.Types.ObjectId, ref: 'Badge', required: true},
    //Goals that "unlocks" the badge. This can be other badge(s), assignment(s) etc.
    goals: {    
        badges: [{ type: Schema.Types.ObjectId, ref: 'Badge', required: false}],
        assignments:
        [{    
            assignment: { type: Schema.Types.ObjectId, ref: 'Assignment', required: true},
            tests: [{ type: Schema.Types.ObjectId, ref: 'Test', required: false}],
            code_size: Number
        }]
    }
});
```
### POST: /features/coursebadge 
    Auth: Access Token
    Usage: Save a coursebadge in the database
    Content-Type: application/json
    Data Params: course_id [string], badge_id [string], goals [object]
Example input:
```
{
    'course_id':'59f6f88b1ac36c0762eb46a9', 
    'badge_id':'59ff02b9d86066321c71afce', 
    'goals':{
        "assignments": [
            {
                "code_size": 50,
                "assignment": "59f8a2a81ac36c0762eb46ae",
                "_id": "59ff2c7c84a2624417528ce1",
                "tests": []
            }
        ]
    }    
}
```

## /features/features

### GET: /features/features/{course_id}
    AUTH: Access Token
    Usage: Get all features for a course

### GET: /features/features/{course_id}/{user_id}
    AUTH: Access Token
    Usage: Get features for a user in a course
    