## HTML
`GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - retrieves information for all users
* `GET /api/users/:id` - retrieves information for a particular user
* `PATCH /api/users/:id` - updates information for a particular user
* `POST /api/users` - signs up user
### `session`
* `GET /api/session` - retrieves information for current session
* `POST /api/session` - logs in user
* `DELETE /api/session` - logs out user
### `albums`
* `GET /api/albums` - retrieves relevant albums (filtered by `data`/`params`)
* `GET /api/albums/:id` - retrieves an album
* `POST /api/albums` - creates an album
* `PATCH /api/albums/:id` - edits an album
* `DELETE /api/albums/:id` - deletes an album
### `tracks`
* `GET /api/tracks` - retrieves relevant tracks (filtered by `data`/`params`)
* `GET /api/tracks/:id` - retrieves a track
* `POST /api/tracks` - creates a track
* `PATCH /api/tracks/:id` - edits a track
* `DELETE /api/tracks/:id` - deletes a track