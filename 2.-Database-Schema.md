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
* belongs to a `creator` referenced with `creator_id`
* index on `creator_id`
## `Comments`
| Column name    | Data type | Details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `content`      | string    | not null                       |
| `commenter_id` | integer   | not null, indexed, foreign key |
| `post_id`      | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* belongs to `commenter` referenced by `commenter_id`
* belongs to `post` referenced by `post_id`
* index on `commenter_id`
* index on `post_id`
## `Likes`
| Column name  | Data type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `liker_id`   | integer   | not null, indexed, foreign key |
| `comment_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* belongs to `liker` referenced by `liker_id`
* belongs to `comment` referenced by `comment_id`
* index on `liker_id`
* index on `comment_id`
## `News Feed` (Joins table)
| Column name  | Data type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id` | integer   | not null, indexed, foreign key |
| `post_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* has many `posts` associated through `post_id`
* belongs to a `user` referenced by `user_id`
* index on `user_id`
* index on `post_id`
## `Friends`
| Column name  | Data type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `friend_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user` referenced by `user_id` has many `friends` referenced by `friend_id`