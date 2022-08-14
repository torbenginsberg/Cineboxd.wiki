## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user info of displayed review and for the User Search feature (profile page)
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `films`
* `GET /api/films` - returns relevant films (filtered by `data`/`params`)
* `GET /api/films/:film_id` - returns film

### `reviews`
* `GET /api/logs` - returns relevant reviews (filtered by `data`/`params`)
* `GET /api/reviews/:review_id` - returns review
* `POST /api/reviews` - create review
* `DELETE /api/reviews/:review_id` - delete review
* `PATCH /api/reviews/:review_id` - edit review

### `likes`
* `POST /api/likes` - like a film
* `DELETE /api/likes/:like_id` - unlike a film

### `ratings`
* `GET /api/ratings/:rating_id` - returns rating
* `POST /api/ratings` - new rating
* `DELETE /api/ratings/:rating_id` - remove rating
* `PATCH /api/ratings/:rating_id` - edit rating

### `logs`
* `GET /api/logs` - returns relevant logs (filtered by `data`/`params`)
* `GET /api/logs/:log_id` - return specific log
* `POST /api/logs` - log a film
* `DELETE /api/logs/:log_id` - remove a log

### `lists`
* `GET /api/lists` - returns relevant lists (filtered by `data`/`params`)
* `GET /api/lists/:list_id` - return list
* `POST /api/lists` - new list
* `DELETE /api/lists/:list_id` - remove list
* `PATCH /api/lists/:list_id` - edit list