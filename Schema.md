# Postgres Database Schema
## users
| column name     | data type |          details          |
|-----------------|:---------:|:-------------------------:|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| birthdate       | date      | not null                  |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| gender          | string    | not null                  |
| height          | integer   | not null                  |
| weight          | integer   | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| create_at       | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## courses
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null, primary key     |
|  creator_id |  integer  | not null, indexed, foreign key |
|     name    |   string  |        not null, indexed       |
|   distance  |   float   |            not null            |
| description |    text   |            not null            |
|  create_at  |  datetime |            not null            |
|  updated_at |  datetime |            not null            |
* creator_id corresponds to users
* index on name
* index on creator_id

## waypoints
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null, primary key     |
|   route_id  |  integer  | not null, indexed, foreign key |
|     lat     |   float   |            not null            |
|     long    |   float   |            not null            |
| route_order |  integer  |            not null            |
|  create_at  |  datetime |            not null            |
|  updated_at |  datetime |            not null            |
* course_id corresponds to a course

## comments
|  column name | data type | details                        |
|-------------:|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| commenter_id | integer   | not null, indexed, foreign key |
| course_id    | integer   | not null, indexed, foreign key |
| body         | text      | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* index on commenter_id, refers to users
*index on course_id, refers to courses

## friends
| column name | data type | details                        |
|------------:|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| friend_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on user_id, refers to users
* index on friend_id, refers to users


