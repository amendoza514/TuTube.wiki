| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, unique          |
| `username`        | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `birth_date`      | date      | not null                  |
| `country`         | string    | not null                  |
| `gender`          | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `udpated_at`      | datetime  | not null                  |