# API References

## LMS to Bridge

**Problem Attempt**
* URL: /api/problem_attempt
* Method: POST
* URL Params:
    - activity
    - user
    - points
    - max_points

Example:
```
POST http://www.example.com/api/problem_attempt
{
    "activity": "428a625n"
    "user": "myusername"
    "points": "3"
    "max_points": "10"
}
```