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
* `GET /api/films/:filmId` - returns film

### `reviews`
* `GET /api/logs` - returns relevant reviews (filtered by `data`/`params`)
* `GET /api/reviews/:reviewId` - returns review
* `POST /api/reviews` - create review
* `DELETE /api/reviews/:reviewId` - delete review
* `PATCH /api/reviews/:reviewId` - edit review

### `likes`
* `POST /api/likes` - like a film
* `DELETE /api/likes/:likeId` - unlike a film

### `ratings`
* `GET /api/ratings/:ratingId` - returns rating
* `POST /api/ratings` - new rating
* `DELETE /api/ratings/:ratingId` - remove rating
* `PATCH /api/ratings/:ratingId` - edit rating

### `logs`
* `GET /api/logs` - returns relevant logs (filtered by `data`/`params`)
* `GET /api/logs/:logId` - return specific log
* `POST /api/logs` - log a film
* `DELETE /api/logs/:logId` - remove a log

### `lists`
* `GET /api/lists` - returns relevant lists (filtered by `data`/`params`)
* `GET /api/lists/:listId` - return list
* `POST /api/lists` - new list
* `DELETE /api/lists/:listId` - remove list
* `PATCH /api/lists/:listId` - edit list