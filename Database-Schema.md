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

***

## Posts
| Column          | type      | details               |
| -------------   |:---------:| ---------------------:|
| id              | integer   | not null, primary key |
| title           | string    | not null, index       |
| content         | string    | not null              |
| description     | text      |                       |
| image_url       | string    |                       |
| type            | string    | not null, index       |
| user_id         | integer   | not null, index       |
| likes           | integer   |                       |
| created_at      | datetime  | not null, index, unique|
| undated_at      | datetime  | not null, index, unique|

***

## UserFollows

| Column            | type      |    details              |
|:-----------------:|:---------:| -----------------------:|
| id                | integer   | not null, primary key   |
| followed_user_id  | integer   | not null, index         |
| following_user_id | integer   | not null, index         |
| created_at        | datetime  | not null, index, unique |
| undated_at        | datetime  | not null, index, unique |

*** 

## PostLikes

| Column        | type      |    details              |
|:-------------:|:---------:| -----------------------:|
| id            | integer   | not null, primary key   |
| user_id       | integer   | not null, index, unique |
| post_id       | integer   | not null                |
| created_at    | datetime  | not null, index, unique |
| undated_at    | datetime  | not null, index, unique |