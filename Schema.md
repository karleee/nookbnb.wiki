# Database Schema

## `users`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key       |
| `email`                   | string        | not null, indexed, unique   |
| `birthday`                   | date        | not null   |
| `password_digest`         | string        | not null                    |
| `session_token`           | string        | not null, indexed, unique   |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |


## `spots`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key       |
| `name`                    | string        | not null, indexed, unique   |
| `latitude`                    | float        | not null  |
| `longitude`                    | float        | not null   |
| `address`                    | string        | not null   |
| `description`                    | text        | not null   |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |


## `bookings`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key            |
| `start_date` .            | date      | not null                         |
| `end_date` .            | date      | not null                         |
| `user_id` .            | integer      | not null, indexed                         |
| `spot_id` .            | integer      | not null, indexed                         |
| `created_at` .            | datetime      | not null                         |
| `updated_at` .            | datetime      | not null                         |

* index on `user_id`
* index on `spot_id`

## `reviews`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key          |
| `user_id`                      | integer       | not null, indexed          |
| `spot_id`                      | integer       | not null, indexed          |
| `body`                      | text       | not null          |
| `created_at` .            | datetime      | not null                       |
| `updated_at` .            | datetime      | not null                       |

* index on `user_id`
* index on `spot_id`