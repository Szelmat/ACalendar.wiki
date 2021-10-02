## Users:
id - PK AUTOINCREMENT int

email address - UNIQUE NOT NULL varchar(255)

password - NOT NULL varchar(255)

## Events:
id - PK AUTOINCREMENT int

userid - FK

title - NOT NULL varchar(255)

description - varchar(16383)

deadline - NOT NULL datetime

created_at - NOT NULL DEFAULT CURRENT_TIMESTAMP datetime

colorid - FK tinyint

## Notifications:
id - PK AUTOINCREMENT int

eventid - FK

typeid - FK NOT NULL tinyint

deadline - NOT NULL datetime

## Notification Types:
id - PK tinyint
name - NOT NULL varchar(100)

## Habits:
id - PK AUTOINCREMENT int

userid - FK

title - NOT NULL varchar(255)

description - varchar(16383)

day_of_the_week - NOT NULL tinyint

colorid - FK tinyint

has_notifications - bool DEFAULT false

## Colors:
id - PK AUTOINCREMENT tinyint

color_name - NOT NULL varchar(100)




## Relationships
Users -one to many-> Events

Users -one to many-> Habits

Events -one to many-> Notifications

Notification Types -one to many-> Notifications

Colors -one to many-> Events

Colors -one to many-> Habits