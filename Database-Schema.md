
# Users
| Column Name     | Data Type  | Details                    |
|-----------------|------------|----------------------------|
| `id`             | integer    | not null, primary key      |
| `username`        | string     | not null,           |
| `email`           | string     | not null, indexed, unique  |
| `password_digest` | string     | not null                   |
| `session_token`   | string     | not null, indexed,  unique |
| `created_at`      | datetime   | not null                   |
| `updated_at`     | datetime   | not null                   |

* `session_token` and `email` is unique 
* `email`, and `session_token` are indexed
* Will have a password that is not included in database to create the `password_digest`


# Servers
| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `creator_id`     | integer    | not null, foreign key, indexed |
| `name`         | string     | not null                       |
| `server_type`  | string     |                                |
| `created_at`   | datetime   | not null                       |
| `updated_at`   | datetime   | not null                       |

* `creator_id` references `users`
* `creator_id` is indexed
* `server_type` used to indicated what template they want to use

# Channels
| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `server_id`    | integer    | not null, foreign key, indexed |
| `name`         | string     | not null                       |
| `created_at`   | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

* `server_id` references `servers`

# Messages

| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `sender_id`    | integer    | not null, foreign key, indexed |
| `chat_id`      | integer    | not null, foreign_key, indexed |
| `body`         | text       | not null                       |
| `created_at`   | datetime   | not null                       |
| `updated_at`   | datetime   | not null                       |

`sender_id` references `users`
`chat_id` references chat

# Direct Messaging

| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `user_id`      | integer    | not null, foreign key, indexed |
| `friend_id`    | integer    | not null, foreign_key, indexed |
| `body`         | text       | not null                       |
| `created_at`   | datetime   | not null                       |
| `updated_at`   | datetime   | not null                       |

* `user_id` and `friend_id` references `users` 
* `user_id` and `friend_id` have indexes

# Friends

| Column Name  | Data Type  | Details                        |
|--------------|------------|--------------------------------|
| `id`           | integer    | not null, primary key          |
| `user_id`     | integer    | not null, foreign key, indexed |
| `friend_id`         | integer     | not null, foreign key, indexed                       |
| `created_at`   | datetime   | not null                       |
| `updated_at`   | datetime   | not null                       |

* `user_id` and `friend_id` references `users`
* `[:user_id, :friend_id], unique: true` are indexed


