## `users`

|column name   | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `email`  | string  | not null, indexed, unique  |
| `display_name`  | string  | not null, unique  |
| `password_digest` | string | not null |
| `session_token`  | string  | not null, indexed, unique  |
| `age`  | integer  | not null  |
| `created_at` | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* index on `email, unique: true`
* index on `session_token, unique: true`

// Indexed items will be used for search purposes.