# Backend (API) Routes

## `session`

* `POST /api/session` - create a new session (log user in)
* `DELETE /api/session` - destroy a session (log user out)

## `users`

* `GET /api/users` - returns user info
* `POST /api/users` - create user account

## `songs`

* `GET /api/songs/:id` - return song
* `POST /api/songs` - upload a song
* `PATCH /api/songs/:id` - update a song
* `DELETE /api/songs/:id` - delete a song

## `comments`

* `POST /api/comments` - post a comment on a song
* `DELETE /api/comments/:id` - delete a comment on a song

# Bonus

## `playlists`

* `GET /api/playlists/:id` - return a playlist
* `POST /api/playlists` - create a playlist
* `PATCH /api/playlists/:id` - update a playlist
* `DELETE /api/playlists/:id` - delete a playlist