###  `users`

| column name       | data type      | <div align="center"> details </div>|
|:------------------|:---------------|:--------------------------|
| `id`              | integer        | not null, primary key     |
| `username`        | string         | not null, indexed, unique |
| `email`           | string         | not null, indexed, unique |
| `session_token`   | string         | not null, indexed, unique |
| `password_digest` | string         | not null                  |
| `is_artist`       | boolean        | not null                  |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |

### `albums`

| column name       | data type      | <div align="center"> details </div> |
|:------------------|:---------------|:--------------------------|
| `id`              | integer        | not null, primary key     |
| `title`           | string         | not null, indexed         |
| `description`     | text           | optional                  |
| `credits`         | text           | optional                  |
| `artist_id`       | integer        | not null, indexed, foreign key         |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |

* `artist_id` references `users` table

### `tracks`

| column name       | data type      | <div align="center"> details </div> |
|:------------------|:---------------|:--------------------------|
| `id`              | integer        | not null, primary key     |
| `title`           | string         | not null, indexed         |
| `description`     | text           | optional                  |
| `credits`         | text           | optional                  |
| `lyrics`          | text           | optional                  |
| `artist_id`       | integer        | not null, indexed, foreign key         |
| `album_id`        | integer        | optional, indexed, foreign key      |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |

* `artist_id` references `users` table
* `album_id` references `albums` table