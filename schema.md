# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `songs`

| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| `id`          | integer   | not null, primary key                 |
| `link`        | string    | not null                              |
| `title`       | string    | not null, indexed, default 'Untitled' |
| `uploader_id` | integer   | not null, indexed, foreign key        |
| `created_at`  | datetime  | not null                              |
| `updated_at`  | datetime  | not null                              |

* index on `title, unique: true`
* `uploader_id` references `users`
* index on `uploader_id`

## `comments`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `song_id`     | integer   | not null, indexed, foreign key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `song_id` references `songs`
* `user_id` references `users`
* index on `song_id`
* index on `user_id`

