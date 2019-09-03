# Database schema

## users
| column name | data type | details |
| --- | ---| --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index on username, unique: true
- index on email, unique: true
- index on session token, unique: true

## observations
| column name | data type | details |
| --- | ---| --- |
| `id` | integer | not null, primary key |
| `observerId` | integer | not null, indexed |
| `taxa` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- observerId references `users`
- index on observerId

## photos
| column name | data type | details |
| --- | ---| --- |
| `id` | integer | not null, primary key |
| `observationId` | integer | not null, indexed, foreign key |
| `observerId` | integer | not null, indexed, foreign key |
| `img_url` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- observerId references `users`
- index on observerId
- index on observationId

## comments
| column name | data type | details |
| --- | ---| --- |
| `id` | integer | not null, primary key |
| `observationId` | integer | not null, indexed, foreign key |
| `observerId` | integer | not null, indexed, foreign key |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- observerId references `users`
- index on observerId
- index on observationId