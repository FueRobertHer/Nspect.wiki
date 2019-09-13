# Database schema

## `users`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `description` | text | default: " is a Nspetor" |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `observations`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `observer_id` | integer | not null, indexed |
| `lat`| float | |
| `lng`| float | |
| `description`| text | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `observer_id` references `users`
- index on `observer_id`

## `identifications`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `observation_id` | integer | not null, indexed, foreign key |
| `observer_id` | integer | not null, indexed |
| `guess` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `observer_id` references `users`
- index on `observer_id`
- index on `observation_id`

## `photos`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `observation_id` | integer | not null, indexed, foreign key |
| `observer_id` | integer | not null, indexed, foreign key |
| `img_url` ??? | ??? | not null | 
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `observer_id` references `users`
- index on `observer_id`
- index on `observation_id`

## `comments`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `observation_id` | integer | not null, indexed, foreign key |
| `observer_id` | integer | not null, indexed, foreign key |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `observer_id` references `users`
- index on `observer_id`
- index on `observation_id`

## `subscriptions`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `subscriber_id` | integer | not null, indexed, foreign key, unique |
| `other_user_id` | integer | not null, indexed, foreign key, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `subscriber_id` references `users`
- `other_user_id` references `users`
- index on `[:subscriber_id, :other_user_id], unique: true`

## `favorites`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key, unique |
| `observation_id` | integer | not null, indexed, foreign key, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `user_id` references `users`
- index on `[:user_id, :observation_id], unique: true`