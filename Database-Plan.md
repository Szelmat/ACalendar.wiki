## Users:
* id - PK AUTOINCREMENT int
* email_address - UNIQUE NOT NULL varchar(255)
* password - NOT NULL varchar(255)

## Events:
* id - PK AUTOINCREMENT int
* user_id - FK
* title - NOT NULL varchar(255)
* description - varchar(16383)
* start_time - NOT NULL datetime
* end_time - NOT NULL datetime
* created_at - NOT NULL DEFAULT CURRENT_TIMESTAMP datetime
* color_id - FK tinyint

## Notifications:
* id - PK AUTOINCREMENT int
* event_id - FK
* type_id - FK NOT NULL tinyint
* trigger_time - NOT NULL datetime

## Notification Types:
* id - PK tinyint
* name - NOT NULL varchar(100)

## Habits:
* id - PK AUTOINCREMENT int
* user_id - FK
* title - NOT NULL varchar(255)
* description - varchar(16383)
* day_of_the_week - NOT NULL tinyint
* color_id - FK tinyint

## Colors:
* id - PK AUTOINCREMENT tinyint
* name - NOT NULL varchar(100)


## Relationships
* Users -one-to-many-> Events
* Users -one-to-many-> Habits
* Events -one-to-many-> Notifications
* Notification Types -one-to-many-> Notifications
* Colors -one-to-many-> Events
* Colors -one-to-many-> Habits

![Database design diagram](https://raw.githubusercontent.com/Szelmat/ACalendar/main/docs/ACalendar_database_design.png)