### Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/search` - returns relevant users by search params
* `GET /api/users/:id` - show a user's page with their uploaded songs
* `POST /api/users` - sign up

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `songs`

* `GET /api/songs/search` - returns relevant songs by search params
* `GET /api/songs/:id` - returns a song
* `POST /api/songs` - upload a song
* `PATCH /api/songs/:id` - upload a song
* `DELETE /api/songs/:id` - delete a song

### `comments`

* `POST /api/songs/:song_id/comments` - comment on a song
* `PATCH /api/songs/:song_id/comments/:id` - edit a comment on a song
* `DELETE /api/songs/:song_id/comments/:id` - delete a comment on a song

Note: comments does not include a `GET` route because we will have these routes render the `api/comments/show.json.jbuilder` view