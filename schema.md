# Database Schema

## users
| column name     | data type | details               |
|-----------------|:---------:|:---------------------:|
| id              | integer   | not null, primary key |
| username        | string    |                       |
| email           | string    |                       |
| password_digest | string    |                       |
| session_token . | string    |                       |
| created_at      | datetime  |                       |
| updated_at .    | datetime  |                       |