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

## `songs`

| column name  | date type  | details  |
|---|---|---|
| `id`   | integer  | not null, primary key  |
| `title` | string  | not null, indexed  |
| `uploaded_id`  | integer  | not null, indexed, foreign key  |
| `created_at` | datetime  | not null  |
| `updated_at` | datetime  | not null  |

* index on `title`
* index on `uploader_id`
* `uploader_id` is a reference to a `user`
* `user` will have many `songs`

## `comments`

| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `content` | string  | not null  |
| `song_id`  | integer  | not null, indexed, foreign key  |
| `commenter_id`  | integer  | not null, indexed, foreign key  |
| `created_at`  | datetime  | not null  |
| `updated_at` | datetime | not null|

* index on `song_id`
* index on `commenter_id`
* `song_id` is a reference to a `song`
* `commenter_id` is a reference to a `user`
* `user` will have many `comments`
* `comment` will belong to `user`

# Bonus

## `playlists`

| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `title`  | string  | not null, indexed  |
| `song_id`  | integer  | not null, foreign key  |
| `user_id` | integer  | not null, foreign key  |
| `created_at`  | datetime  | not null  |
| `updated_at` | datetime | not null |

* index on `title`
* `song_id` is a reference to a `song`
* `user_id` is a reference to a `user`
* playlist will belong to a `user`
* playlist will have many `songs`