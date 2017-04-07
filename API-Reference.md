# API References

## LMS to Bridge

**Problem Attempt**: Submit a problem attempt result for a student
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

## Bridge to Engine
**Transaction**: Submit a problem result attempt for a student
* URL: /api/transaction
* Method: POST
* URL Params:
    - activity
    - user
    - points

Example:
```
POST http://www.engineexample.com/api/problem_attempt
{
    // TODO
}
```

**Activity**: Get an activity recommendation for a student
* URL: /api/activity
* Method: GET
* URL Params:
    - user
    - module

Example:
```
GET http://www.exampleengine.com/api/activity
{
  // TODO
}

Response:
{
    // TODO
}
```