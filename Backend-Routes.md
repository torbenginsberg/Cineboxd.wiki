## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users`
* `POST /api/users`

### `session`
* `POST /api/session`
* `DELETE /api/session`

### `films`
* `GET /api/films` - returns relevant films (filtered by `data`/`params`)
* `GET /api/films/:id`

### `reviews`
* `GET /api/reviews/:id`
* `POST /api/reviews`
* `DELETE /api/reviews/:id`
* `PATCH /api/reviews/:id`

### `likes`
* `POST /api/likes`
* `DELETE /api/likes/:id`

### `ratings`
* `GET /api/ratings/:id`
* `POST /api/ratings`
* `DELETE /api/ratings/:id`
* `PATCH /api/ratings/:id`

### `logs`
* `GET /api/logs` - returns relevant logs (filtered by `data`/`params`)
* `GET /api/logs/:id`
* `POST /api/logs`
* `DELETE /api/logs/:id`

### `lists`
* `GET /api/lists` - returns relevant lists (filtered by `data`/`params`)
* `GET /api/lists/:id`
* `POST /api/lists`
* `DELETE /api/lists/:id`
* `PATCH /api/lists/:id`