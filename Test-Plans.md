# API Test Plan

## /api/login
User login endpoint
* POST
    * valid credentials:
        * JWT token
        * redirect (303)
    * invalid:
        * error message


## /api/register
User register endpoint
* POST
    * valid credentials:
        * JWT token
        * created (201)
    * invalid:
        * error message

## /api/users/{id}
Read or edit the info of user with the id of {id}
* GET
    * valid parameter:
        * JWT token
        * JSON data (200)
    * invalid:
        * forbidden (403)
* PUT
    * valid parameter:
        * JWT token
        * redirect (303)
    * invalid:
        * forbidden (403)
        * error message

## /api/users/{id}/events
Read or add new events to the user's events whose id is {id}
* GET
    * valid parameter:
        * JWT token
        * JSON data (200)
    * invalid:
        * forbidden (403)
        * error message
* POST
    * valid parameter:
        * JWT token
        * created (201)
    * invalid:
        * forbidden (403)
        * error message

## /api/users/{id}/habits
Read or add new habits to the user's habits whose id is {id}
* GET
    * valid parameter:
        * JWT token
        * JSON data (200)
    * invalid:
        * forbidden (403)
        * error message
* POST
    * valid parameter:
        * JWT token
        * created (201)
    * invalid:
        * forbidden (403)
        * error message

## /api/users/{user_id}/events/{event_id}
Get or edit a certain user's certain event with the id of {event_id} of {user_id}
* GET
    * valid parameter:
        * JWT token
        * JSON data (200)
    * invalid:
        * forbidden (403)
        * error message
* PUT
    * valid parameter:
        * JWT token
        * redirect (303)
    * invalid:
        * forbidden (403)
        * error message

## /api/users/{user_id}/habits/{habit_id}
Get or edit a certain user's certain habit with the id of {habit_id} of {user_id}
* GET
    * valid parameter:
        * JWT token
        * JSON data (200)
    * invalid:
        * forbidden (403)
        * error message
* PUT
    * valid parameter:
        * JWT token
        * redirect (303)
    * invalid:
        * forbidden (403)
        * error message

## /api/users/{user_id}/events/{event_id}/notifications/{notification_id}
Get or delete a certain user's certain event's all notifications (email, desktop, etc.)
* GET
    * valid parameter:
        * JWT token
        * JSON data (200)
    * invalid:
        * forbidden (403)
        * error message
* PUT
    * valid parameter:
        * JWT token
        * redirect (303)
    * invalid:
        * forbidden (403)
        * error message
* DELETE
    * valid parameter:
        * OK (200)
    * invalid:
        * forbidden (403)
        * error message