# `films`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed              |
| `year`            | integer       | not null, indexed              |
| `length`          | string        | not null                       |
| `director_id`     | integer       | not null, indexed, foreign key |
| `actor_id`        | integer       | not null, indexed, foreign key |
| `summary`         | text          | not null                       |
| `genre`           | string        | not null, indexed              |
| `poster_path`     | string        | not null, indexed              |
| `background_path` | string        | not null, indexed              |
| `avg_rating`      | integer       | not null                       |

* index on `title`
* index on `year`
* index on `director_id` and `actor_id`
* index on `genre`, `poster_path` and `background_path`
* `has_many likes`
* `has_many ratings`
* `has_many reviews`
* `has_many logs`