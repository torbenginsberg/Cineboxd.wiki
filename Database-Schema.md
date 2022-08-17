## `films`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed              |
| `year`            | integer       | not null, indexed              |
| `length`          | string        | not null                       |
| `director_id`     | integer       | not null, indexed, foreign key |
| `summary`         | string        | not null                       |
| `genre`           | string        | not null, indexed              |
| `avg_rating`      | integer       | not null                       |

* index on `title`
* index on `year`
* index on `director_id`
* `has_many likes`
* `has_many ratings`
* `has_many reviews`
* `has_many logs`
* `has_many castings`

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `session_token`   | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* `has_many logged_films`
* `has_many watchlist_films`
* `has_many likes`
* `has_many reviews`
* `has_many ratings`
* `has_many lists`

## `reviews`

| **column name**     | **data type** | **details**                    |
|---------------------|---------------|--------------------------------|
| `id`                | integer       | not null, primary key          |
| `user_id`           | integer       | not null, indexed, foreign key |
| `film_id`           | integer       | not null, indexed, foreign key |
| `date_watched`      | date          | indexed                        |
| `body`              | text          | indexed                        |
| `rating`            | integer       | indexed                        |
| `like`              | boolean       | indexed                        |
| `rewatch`           | boolean       | indexed                        |
| `contains_spoilers` | boolean       | indexed                        |

* index on `user_id`
* index on `film_id`
* index on `date_watched`
* index on `body`
* index on `rating`
* index on `like`
* index on `rewatch`
* index on `contains_spoilers`
* `belongs_to author`
* `belongs_to film`

## `likes`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `film_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on `[:user_id, :film_id], unique: true`
* `belongs_to liker`
* `belongs_to film`

## `ratings`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `film_id`       | integer       | not null, indexed, foreign key |
| `value`         | integer       | not null, indexed              |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on `[:user_id, :film_id], unique: true`
* index on `value`
* `belongs_to user`
* `belongs_to film`

## `logs`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `film_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on `[:user_id, :film_id], unique: true`
* `belongs_to liker`
* `belongs_to film`

## `lists`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null, indexed     |
| `description`   | string        | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* index `[:title, :user_id], unique: true`
* index `user_id`
* `belongs_to user`

## `actors`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |

* index `:name, unique: true`
* index `id`
* `has_many castings`

## `castings`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `actor_id`      | integer       | not null, foreign key, indexed |
| `film_id`       | integer       | not null, foreign key, indexed |

* index on `[:actor_id, :film_id], unique: true`
* `belongs_to actor`
* `belongs_to film`