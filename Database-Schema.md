## `Users`
| Column name           | Data type | Details                   |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `email`           | string   | not null, indexed, unique |
| `first_name`      | string   | not null                  |
| `last_name`       | string   | not null                  |
| `birthday`        | string   | not null                  |
| `gender`          | string   | not null                  |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |
* index on `username, unique: true
* index on `session_token, unique: true
## `Posts`
| Column name  | Data type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `content`    | string    | not null              |
| `creator_id` | integer   | not null, indexed, foreign key|
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* belongs to a `user` referenced with `creator_id`
* index on `creator_id`