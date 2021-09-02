
# `users`
| Column Name     | Data Type  | Details                    |
|-----------------|------------|----------------------------|
| `id`             | integer    | not null, primary key      |
| `username`        | string     | not null,           |
| `email`           | string     | not null, indexed, unique  |
| `password_digest` | string     | not null                   |
| `session_token`   | string     | not null, indexed,  unique |
| `created_at`      | datetime   | not null                   |
| `updated_at`     | datetime   | not null                   |

* `session_token` and `email` is unique and indexed
* Will have a password that is not included in database to create the `password_digest`


# `servers`
| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `creator_id`     | integer    | not null, foreign key, indexed |
| `name`         | string     | not null                       |
| `created_at`   | datetime   | not null                       |
| `updated_at`   | datetime   | not null                       |

* `creator_id` references `users`
* `creator_id` is indexed

# `channels`
| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `server_id`    | integer    | not null, foreign key, indexed |
| `name`         | string     | not null                       |
| `created_at`   | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

* `server_id` references `servers`
* `server_id` is indexed

# `messages`

| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `sender_id`    | integer    | not null, foreign key, indexed |
| `chat_id`      | integer    | not null, foreign_key, indexed |
| `server_id`      | integer    | not null, foreign_key, indexed |
| `channel_id`      | integer    | not null, foreign_key, indexed |
| `body`         | text       | not null                       |
| `created_at`   | datetime   | not null                       |
| `updated_at`   | datetime   | not null                       |

* `sender_id` references `users`
* `chat_id` references `messages`
* `server_id`  references `servers`
* `channel_id` references `channels`
* `chat_id`, `sender_id`, `channel_id` and `server_id` are indexed

# `friends`

| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `user_id`     | integer    | not null, foreign key, indexed |
| `friend_id`         | integer     | not null, foreign key, indexed                       |
| `created_at`   | datetime   | not null                       |
| `updated_at`   | datetime   | not null                       |

* `user_id` and `friend_id` references `users`
* `[:user_id, :friend_id], unique: true` are indexed


# `user_servers`

| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `user_id`     | integer    | not null, foreign key, indexed |
| `server_id`         | integer     | not null, foreign key, indexed                       |
| `created_at`   | datetime   | not null                       |
| `updated_at`   | datetime   | not null                       |

* `user_id` references `users`
* `server_id` references `servers`
* `user_id` and `server_id` are indexed


