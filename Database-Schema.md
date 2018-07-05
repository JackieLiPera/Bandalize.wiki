# Database Schema

## Users

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| id| integer |not null, primary key      |
| email | string|not null, indexed, unique|
| password digest  | string| not null     |
| session token | string| not null, indexed, unique  |
| created_at  | date time|  not null      |
| updated_at  | date time |  not null     |

* Index on email, unique: true
* Index on session_token, unique: true

## Artists

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| id      | intege | not null, primary key|
| name  | string |    not null, indexed   |
| image_url  | string| not null           |
| on tour      | boolean| not null        |
| event_id | integer |                    |
| tracker_id | integer | not null, indexed|
| created_at  | date time|  not null      |
| updated_at  | date time |  not null     |

* Index on name, tracker_id
* An `Artist` has many `User`s who track the artist (`tracker_id`)
* An `Artist` can have many `Event`s but doesn't have to if they are not on tour
* Does artist name need to be unique?

## Events

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| id| integer  | not null, primary key    |
| date     | datetime |    not null       |
| time  | datetime |    not null          |
| venue  | string | not null              |
| location  | string |    not null        |
| user_id | integer | not null, indexed   |
| artist_id | integer | not null, indexed |
| created_at  | date time|  not null      |
| updated_at  | date time |  not null     |

* index on user_id, artist_id
* `Event` has many `User`s who RSVP (`user_id`)
* `Event` belongs to an `Artist` (`artist_id`)

## RSVPs

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| user_id | integer  | not null           |
| event_id  | datetime |    not null      |
| time  | datetime |    not null          |
| venue  | string | not null              |

* An `Event` has many `RSVP`s
* An `RSVP` belongs to a `User`

## Tracked Artists

|  Column Name  |  Data Type  |  Details  |
| ------------- | ------------|-----------|
| user_id | integer  | not null           |
| artist_id  | datetime |    not null     |

* An `Artist` has many trackers (`User`)
* A `User` tracks many `Artist`s