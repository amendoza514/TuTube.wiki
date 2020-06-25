### `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, unique, indexed         |
| `username`        | string    | not null, unique          |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `birth_date`      | date      | not null                  |
| `country`         | string    | not null                  |
| `gender`          | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
 * index on `username, unique: true`
 * index on `email, unique: true`
 * index on `session_token, unique: true`


### `videos`
| column name        | data type | details                       |
|--------------------|-----------|-------------------------------|
| `id`                 | integer   | not null, primary key         |
| `user_id`            | integer   | not null, indexed, foreign key |
| `title`              | string    | not null, indexed                      |
| `description`        | string    |                               |
| `category`           | string    |                               |
| `tags`               | string    |                               |
| `comment_visibility` | string    | not null                      |
| `video_visibility`   | string    | not null                      |
| `updated_at`         | datetime  | not null                      |
| `created_at`         | datetime  | not null                      |
 * index on `user_id,`
 * `user_id` references `users`
 * index on `title`



### `comments`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `video_id`     | integer   | not null, indexed, foreign key |
| `content`     | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

 * index on `user_id`
 * index on `video_id`
 * `user_id` references `users`

### `likes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `likeable_id`     | integer   | not null, indexed, foreign key |
| `likeable_type`     | string   | not null |
| `video_id`     | integer    | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

 * index on `video_id, unique: true`
 * index on `[likeable_id, user_id, likeable_type], unique: true`
 * `user_id` references `users`
 * `video_id` references `videos`

### `dislikes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `video_id`     | integer    | not null, indexed, foreign key |
| `dislikeable_id`     | integer   | not null, indexed, foreign key |
| `dislikeable_type`     | string   | not null |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

 * index on `video_id, unique: true`
 * index on `[dislikeable_id, user_id, dislikeable_type], unique: true`
 * `user_id` references `users`
 * `video_id` references `videos`

### `subscribes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `creator_id`     | integer    | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

 * index on `creator_id`
 * `user_id` references `users`
 * `creator_id` references `users`
 *index on `[user_id, creator_id], unique: true`
