# Database Schema

## users
| column name     | data type | details                   |
|-----------------|:---------:|:-------------------------:|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on username
* index on email, unique: true
* index on session_token, unique: true

## shows

| column name     | data type | details                   |
|-----------------|:---------:|:-------------------------:|
| id              | integer   | not null, primary key     |
| title           | string    | not null, indexed, unique |
| genre           | string    | not null, indexed         |
| year            | integer   | not null                  |
| maturity rating | string    | not null                  |
| title_card_link | string    | not null                  |
| description     | string    | not null                  |
| video_link      | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on title, unique: true
* index on genre

## lists

| column name     | data type | details                      |
|-----------------|:---------:|:----------------------------:|
| id              | integer   |not null, primary key         |
| user_id         | integer   |not null, indexed, foreign key|
| show_id         | integer   |not null, indexed, foreign key|
| created_at      | datetime  |not null                      |
| updated_at      | datetime  |not null                      |
* user_id references users
* show_id references shows