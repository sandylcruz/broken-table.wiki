# Postgres Database Schema

## `users`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, unique, indexed |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `restaurants`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null, unique, indexed |
| `location` | string | not null |
| `description` | text | not null |
| `rating` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `name, unique: true`

## `reservation`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `restaurant_id` | integer | not null, unique, indexed |
| `user_id` | integer | not null, unique, indexed |
| `party_size` | integer | not null |
| `date` | datetime | not null |
| `start_time` | integer | not null |
| `session_token` | string | not null |
| `status` | string | default: "PENDING", null: false |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `restaurant_id` references `restaurants`
* `user_id` references `users`
* index on `restaurant_id`
* index on `user_id`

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

* `restaurant_id` references `restaurants`
* `user_id` references `users`
* index on `restaurant_id`
* index on `user_id`

## `favorites`

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `restaurant_id` | integer | not null, unique, indexed |
| `user_id` | integer | not null, unique, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `restaurant_id` references `restaurants`
* `user_id` references `users`
* index on `[:restaurant_id, :user_id]`, unique: true
* index on `user_id`


