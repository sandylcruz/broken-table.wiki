# Postgres Database Schema

## `favorites`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `restaurant_id` | integer | not null, unique, indexed |
| `user_id` | integer | not null, unique, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:restaurant_id, :user_id], unique: true`
* index on `user_id`
* `restaurant_id` references `restaurants`
* `user_id` references `users`

## `reservation`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `restaurant_id` | integer | not null, unique, indexed |
| `user_id` | integer | not null, unique, indexed |
| `party_size` | integer | not null |
| `date` | date | not null |
| `time_slot` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `restaurant_id`
* index on `user_id`
* `restaurant_id` references `restaurants`
* `user_id` references `users`

## `restaurants`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `submitter_id` | integer | not null |
| `name` | string | not null, unique, indexed |
| `location` | string | not null |
| `latitude` | text | not null |
| `longitude` | text | not null |
| `description` | text | not null |
| `breakfast_capacity` | integer | not null |
| `lunch_capacity` | integer | not null |
| `dinner_capacity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:latitude, :longitude], unique: true`
* index on `name`
* index on `submitter_id`

## `reviews`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `restaurant_id` | integer | not null, unique, indexed |
| `user_id` | integer | not null, unique, indexed |
| `rating` | integer | not null |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `restaurant_id`
* index on `user_id`
* `restaurant_id` references `restaurants`
* `user_id` references `users`

## `users`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, unique, indexed |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `phone_number` | string | not null |
| `city` | string | not null |
| `state` | string | not null |
| `name` | string | not null |
| `session_token` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `username, unique: true`
