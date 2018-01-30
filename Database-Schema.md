# Schema

## Users

| Column          | type      |    details              |
| -------------   |:---------:| -----------------------:|
| id              | integer   | not null, primary key   |
| username        | string    | not null, index, unique |
| password_digest | string    | not null                |
| email           | string    | not null, index, unique |
| session_token   | string    | not null, index, unique |
| created_at      | datetime  | not null, index, unique |
| undated_at      | datetime  | not null, index, unique |

###

## Posts
| Column          | type      | details               |
| -------------   |:---------:| ---------------------:|
| id              | integer   | not null, primary key |
| title           | string    | not null, index       |
| content         | string    | not null              |
| type            | string    | not null, index       |
| user_id         | integer   | not null, index       |
| likes           | integer   |                       |
| created_at      | datetime  | not null, index, unique|
| undated_at      | datetime  | not null, index, unique|

###
##

| Column          | type      |    details              |
| -------------   |:---------:| -----------------------:|
| id              | integer   | not null, primary key   |
| username        | string    | not null, index, unique |
| password_digest | string    | not null                |
| email           | string    | not null, index, unique |
| session_token   | string    | not null, index, unique |
| created_at      | datetime  | not null, index, unique |
| undated_at      | datetime  | not null, index, unique |
