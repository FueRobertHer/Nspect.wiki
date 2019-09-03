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
- index on username
- index on email
- index on session token

## observations
| column name | data type | details |
| --- | ---| --- |
| `taxa` | 

## observationPhotos
| column name | data type | details |
| --- | ---| --- |

