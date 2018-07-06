# Database Schema

## Users

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| id| integer |not null, primary key      |
| email | string|not null, indexed, unique|
| password digest  | string| not null     |
| session token | string| not null, indexed, unique  |
| created_at  | datetime|  not null      |
| updated_at  | datetime |  not null     |

* Index on email, unique: true
* Index on session_token, unique: true

## Artists

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| id      | integer | not null, primary key|
| name  | string |    not null, indexed   |
| image_url  | string| not null           |
| on tour      | boolean| not null        |
| genre | string| not null |                 
| created_at  | datetime|  not null      |
| updated_at  | datetime |  not null     |

* Index on name
* An `Artist` can have many `Event`s but doesn't have to if they are not on tour

## Events

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| id| integer  | not null, primary key    |
| date     | date |    not null           |
| time  | datetime |    not null          |
| venue_id  | string | not null, indexed, foreign key|
| artist_id | integer | not null, indexed, foreign key|
| created_at  | datetime|  not null      |
| updated_at  | datetime |  not null     |

* index on artist_id, venue_id
* `Event` belongs to an `Artist` and `Venue`

## Venues

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| id | integer | not null, primary key    | 
| name | string  | not null               |
| address | string| not null              |
| city | string  | not null               |
| state | string| not null                | 
| country | string  | not null            |
| latitude | string| not null             | 
| longitude | string  | not null          |

* a `Venue` has many `Event`s

## RSVPs

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| user_id | integer  | not null           |
| event_id  | datetime |    not null      |
| created_at | datetime  | not null       |

* An `Event` has many `RSVP`s
* An `RSVP` belongs to a `User`

## Tracked Artists

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| user_id | integer  | not null           |
| artist_id  | datetime |    not null     |

* An `Artist` has many trackers (`User`)
* A `User` tracks many `Artist`s