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
| `description` | text | |
| `manager_id` | integer | not null, foreign key, indexed |
| `ideal_project_length` | integer | not null |
* `ideal_project length` is a integer of days
* `manager_id` refers to users id


## `Tasks`

| Column name | datatype | details |
| ----------- | ----------- | ----------|
| `title` | text | not null |
| `time` | integer | not null |
| `completed` | boolean | inclusion(true, false), indexed |
| `team_member_id` | integer | not null, indexed, foreign key |
| `project_id` | integer | not null, indexed, foreign key |
* `project_id` refers to `id` of a project object
* `team_member_id` refers to `id` of user object