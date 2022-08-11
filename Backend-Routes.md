## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user info of displayed review and for the User Search feature (profile page)
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `films`
* `GET /api/films` - returns relevant films (filtered by `data`/`params`)
* `GET /api/films/:id` - returns film

### `reviews`
* `GET /api/logs` - returns relevant reviews (filtered by `data`/`params`)
* `GET /api/reviews/:id` - returns review
* `POST /api/reviews` - create review
* `DELETE /api/reviews/:id` - delete review
* `PATCH /api/reviews/:id` - edit review

### `likes`
* `POST /api/likes` - like a film
* `DELETE /api/likes/:id` - unlike a film

### `ratings`
* `GET /api/ratings/:id` - returns rating
* `POST /api/ratings` - new rating
* `DELETE /api/ratings/:id` - remove rating
* `PATCH /api/ratings/:id` - edit rating

### `logs`
* `GET /api/logs` - returns relevant logs (filtered by `data`/`params`)
* `GET /api/logs/:id` - return specific log
* `POST /api/logs` - log a film
* `DELETE /api/logs/:id` - remove a log

### `lists`
* `GET /api/lists` - returns relevant lists (filtered by `data`/`params`)
* `GET /api/lists/:id` - return list
* `POST /api/lists` - new list
* `DELETE /api/lists/:id` - remove list
* `PATCH /api/lists/:id` - edit list