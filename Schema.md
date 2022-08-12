## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary_key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
*  `has_many reviews_made`
*  `has_many listings`
*  `has_many reservations`



## `listings`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null, indexed              |
| `reserved_status` | boolean   | not null                       |
| `owner_id`        | integer   | not null, indexed, foreign key |
| `description`     | text      | not null                       |
| `rooms`           | integer   | not null                       |
| `longitude`       | float     | not null                       |
| `latitude`        | float     | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `title`
* index on `owner_id`
* `owner_id` references users
*  `has_many reviews`
*  `belongs_to owner`
*  `has_many reservations`




## `reservation`

| **column name**     | **data type** | **details** |
|---------------------|---------------|-------------|
| `id`                | integer       | not null, primary key    |
| `listing_id`        | integer       | not null, indexed, foreign key    |
| `reserver_id`       | integer       | not null, foreign key    |
| `reservation_start` | datetime      | not null    |
| `reservation_end`   | datetime      | not null    |
| `created_at`        | datetime      | not null    |
| `updated_at`        | datetime      | not null    |

* index on `listing_id`
* `listing_id` references listings
* `reserver_id` references users
*  `belongs_to reserver`
*  `has_one listing`



## `reviews`

| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | integer   | not null, primary key          |
| `reviewer_id`         | integer   | not null, foreign key          |
| `reviewed_listing_id` | integer   | not null, indexed, foreign key |
| `body`                | text      | not null                       |
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |

* index on `reviewed_listing_id` 
* `reviewer_id` references users
* `reviewed_listing_id` references listings
* `belongs_to reserver`
* `belongs_to listing`


