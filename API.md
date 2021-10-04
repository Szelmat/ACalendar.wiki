# API Endpoints
## /api/login
User login endpoint
* POST

## /api/register
User register endpoint
* POST

## /api/users/{id}
Read or edit the info of user with the id of {id}
* GET
* PUT

## /api/users/{id}/events
Read or add new events to the user's events whose id is {id}
* GET
* POST

## /api/users/{id}/habits
Read or add new habits to the user's habits whose id is {id}
* GET
* POST

## /api/users/{user_id}/events/{event_id}
Get or edit a certain user's certain event with the id of {event_id} of {user_id}
* GET
* PUT

## /api/users/{user_id}/habits/{habit_id}
Get or edit a certain user's certain habit with the id of {habit_id} of {user_id}
* GET
* PUT

## /api/users/{user_id}/events/{event_id}/notifications/{notification_id}
Get or delete a certain user's certain event's all notifications (email, desktop, etc.)
* PUT
* DELETE