## users
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary_key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

index on `username`, `email`, `session_token`


## listings
| **column name**   | **data type** | **details**            |
|-------------------|---------------|------------------------|
| `id`              | integer       | not null, primary_key, |
| `title`           | string        | not null, indexed      |
| `reserved_status` | boolean       | not null               |
| `owner_id`        | integer       | not null, indexed, foreign key      |
| `description`     | text          | not null               |
| `created_at`      | datetime      | not null               |
| `updated_at`      | datetime      | not null               |

## reservations

| **column name**     | **data type** | **details** |
|---------------------|---------------|-------------|
| `id`                | integer       | not null, primary key    |
| `listing_id`        | integer       | not null, foreign key    |
| `reserver_id`       | integer       | not null, foreign key    |
| `reservation_start` | datetime      | not null    |
| `reservation_end`   | datetime      | not null    |
| `created_at`        | datetime      | not null    |
| `updated_at`        | datetime      | not null    |

## reviews

| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | integer   | not null, primary key          |
| `reviewer_id`         | integer   | not null, foreign key          |
| `reviewed_listing_id` | integer   | not null, indexed, foreign key |
| `body`                | text      | not null                       |
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |

