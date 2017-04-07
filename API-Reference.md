# LMS to Bridge
## Problem Attempt 
Submit a problem attempt result for a student

* URL: /api/problem_attempt
* Method: POST
* URL Params:
    - activity
    - user
    - points
    - max_points

Example:
```
POST http://www.bridgeexample.com/api/problem_attempt
{
    "activity": "428a625n"
    "user": "myusername"
    "points": "3"
    "max_points": "10"
}
```

# Bridge to Engine
## Transaction
Submit a problem result attempt for a student

* URL: /api/transaction
* Method: POST
* URL Params:
    - course_id
    - activity_id
    - student_id
    - result

Example:
```
POST http://www.engineexample.com/api/problem_attempt
{
    "course_id":"5",
    "activity_id":"2",
    "student_id":"120",
    "result":"incorrect"
}
```

## Activity
Get an activity recommendation for a student

* URL: /api/activity
* Method: GET
* URL Params:
    - course_id
    - problem_id
    - student_id

Example request:
```
GET http://www.exampleengine.com/api/activity
{
  "course_id":"5",
  "activity_id":"2",
  "student_id":"1701"
}
```
Example Response:
```
{
    "activity_id":"5"
}
```