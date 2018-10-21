### Database Schema

## `Users`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |


## `Projects`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `title` | string | not null, primary key |
| `P` | string | not null |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |

## `Tasks`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |