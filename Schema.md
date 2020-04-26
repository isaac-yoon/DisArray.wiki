# DisArray

## Minimal Viable Product Features
1. Servers
2. Channels within servers
3. Live Chat
4. Direct Messaging via private servers

## Bonus Features
1. Friends


### `users`
| **Column Name**           | Data Type     | Details                   |
| --------------------- |:-------------:| -------------------------:|
| `id`                  | integer       | not null, primary key     |
| `username`            | string        | not null, indexed, unique |
| `email`               | string        | not null, indexed, unique |
| `password_digest`     | string        | not null                  |
| `session_token`       | string        | not null, indexed, unique |
| `created_at`          | datetime      | not null                  |
| `updated_at`          | datetime      | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

### `friends`
| Column Name           | Data Type     | Details                   |
| --------------------- |:-------------:| -------------------------:|
| `id`                  | integer       | not null, primary key     |
| `user_id_1`           | integer       | not null, indexed, unique |
| `user_id_2`           | integer       | not null, indexed, unique |
| `created_at`          | datetime      | not null                  |
| `updated_at`          | datetime      | not null                  |
- index on `[user_id_1, user_id_2]`, unique: true
- `user_id_1` references `User`
- `user_id_2` references `User`

### `servers`
| Column Name           | Data Type     | Details                        |
| --------------------- |:-------------:| ------------------------------:|
| `id`                  | integer       | not null, primary key          |
| `server_name`         | string        | not null                       |
| `owner_id`            | integer       | not null, foreign key, indexed |
| `created_at`          | datetime      | not null                       |
| `updated_at`          | datetime      | not null                       |

- `owner_id` references `users`
- index on `owner_id`
- `channel_id` references `channels`
- index on `channel_id`

### `channels`
| Column Name           | Data Type     | Details                        |
| --------------------- |:-------------:| ------------------------------:|
| `id`                  | integer       | not null, primary key          |
| `channel_name`        | string        | not null                       |
| `server_id`           | integer       | not null, foreign key, indexed |
| `created_at`          | datetime      | not null                       |
| `updated_at`          | datetime      | not null                       |

- `owner_id` references `users`
- index on `owner_id`
- `server_id` references `servers`
- index on `server_id`


### `users` joins `channels`
| Column Name            | Data Type     | Details                        |
| ---------------------- |:-------------:| ------------------------------:|
| `id`                   | integer       | not null, primary key          |
| `user_id`              | integer       | not null, foreign key          |
| `channel_id`           | integer       | not null, foreign key          |
| `admin`                | boolean       | not null                       |

- `user_id` references `users`
- index on `user_id`
- `channel_id` references `channels`
- index on `channel_id`

### `channel_messages`
| Column Name           | Data Type     | Details                        |
| --------------------- |:-------------:| ------------------------------:|
| `id`                  | integer       | not null, primary key          |
| `body`                | text          | not null                       |
| `author_id`           | integer       | not null, foreign key, indexed |
| `channel_id`          | integer       | not null, foreign key, indexed |
| `created_at`          | datetime      | not null                       |
| `updated_at`          | datetime      | not null                       |

- `author_id` references `users`
- index on `author_id`
- `administrator_id` references `users`
- index on `administrator_id`
- `channel_id` references `channels`
- index on `channel_id`
- `user_id` references `users`
- index on `user_id`


### `direct_messages`
| Column Name           | Data Type     | Details                        |
| --------------------- |:-------------:| ------------------------------:|
| `id`                  | integer       | not null, primary key          |
| `body`                | text          | not null                       |
| `receiver_id`         | integer       | not null, foreign key, indexed |
| `sender_id`           | integer       | not null, foreign key, indexed |
| `created_at`          | datetime      | not null                       |
| `updated_at`          | datetime      | not null                       |

- `receiver_id` references `users`
- index on `receiver_id`
- `sender_id` references `users`
- index on `sender_id`
