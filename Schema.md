### Database Schema


## `Users`

| Column name | datatype | details |
| ----------- | ----------- | ---------- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
<br/>

## `Projects`

| Column name | datatype | details |
| ----------- | ----------- | ---------- |
| `id` | integer | not null, primary key |
| `title` | string | not null|
| `description` | text | |
| `managerId` | integer | not null, foreign key, indexed |
| `idealProjectLength` | integer | not null |
* `idealProject length` is a integer of days
* `managerId` refers to users id
<br/>


## `Tasks`

| Column name | datatype | details |
| ----------- | ----------- | ---------- |
| `id` | integer | not null, primary key |
| `title` | text | not null |
| `time` | integer | not null |
| `completed` | boolean | inclusion(true, false), indexed |
| `teamMemberId` | integer | not null, indexed, foreign key |
| `projectId` | integer | not null, indexed, foreign key |
* `projectId` refers to `id` of a project object
* `teamMemberId` refers to `id` of user object
<br/>



------------------------------------------
Joins tables are for our understanding as of proposal deadline, this schema will be updated as we continue to learn about noSQL databases ( ie. These joins tables may not be necessary and can be added into the schema of the user, project, and task model itself).


<br/>

## `Team Assignments`

| Column name | datatype | details |
| ----------- | ----------- | ---------- |
| `id` | integer | not null, primary key |
| `projectId` | integer | not null, indexed, foreign key |
| `teamMemberId` | integer | not null, indexed, foreign key |
* `projectId` refers to `id` of project object
* `teamMemberId` refers to `id` of user object
* index on `[projectId, teamMemberId], unique: true`
<br/>



 ## `Task Dependencies`

| Column name | datatype | details |
| ----------- | ----------- | ---------- |
| `id` | integer | not null, primary key |
| `taskId` | integer | not null, indexed, foreign key |
| `preReqId` | integer | not null, indexed, foreign key |
* `taskId` refers to `id` of task object
* `preReqId` refers to `id` of task object
* index on `[taskId, preReqId], unique: true`
