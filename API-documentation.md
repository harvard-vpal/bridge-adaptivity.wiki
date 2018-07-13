See our API documentation on SwaggerHub:
* bridge: TODO
* engine: https://app.swaggerhub.com/apis/alosi/engine/2.0.0

# LMS to Bridge
## Problem Attempt 
Submit a problem attempt result for a student

* URL: /api/problem_attempt
* Method: POST
* Request parameters:
    - activity
    - user
    - points
    - max_points

Example request:
```
POST http://www.bridge-example.com/api/problem_attempt
{
    "activity": "428a625n"
    "user": "myusername"
    "points": "3"
    "max_points": "10"
}
```

# Bridge to Engine
## Transaction
Submit a problem result attempt for a student.

* URL: /api/transaction
* Method: POST
* Request parameters:
    - course_id
    - activity_id
    - user_id
    - result

Example request:
```
POST http://www.engine-example.com/api/transaction
{
    "course_id":"5",
    "activity_id":"2",
    "user_id":"120",
    "result":"0.5"
}
```

## Activity
Get an activity recommendation for a student

* URL: /api/activity
* Method: GET
* URL Params:
    - course_id
    - activity_id
    - user_id

Example request:
```
GET http://www.example-engine.com/api/activity
{
  "course_id":"5",
  "activity_id":"2",
  "user_id":"1701"
}
```
Example Response:
```
{
    "activity_id":"5"
}
```