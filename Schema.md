Placeholder for schemas

## `recommendations`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `rec_name` | string  | not null, indexed  |
| `description` | text | not null |
| `city_name` | integer | not null |
| `state` | integer | |
| `province` | integer | |
| `country` | integer |not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

## `cities`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `city` | string  | not null, indexed  |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |


## `reviews`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `title` | string  | not null |
| `body` | text  | not null |
| `user_id` | integer  | not null, indexed  |
| `rec_id` | integer  | not null |
| `rating` | integer  | not null |
| `photo` | string  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |


## `tags`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `tag` | string  | not null, indexed |
| `category` | string  | not null, indexed |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |


## `tags-recommendation joins table`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key |
| `tag_id` | integer  | not null, indexed |
| `rec_id` | integer  | not null |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |


## `users`
| column name  | data type   | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `first_name` | string  | not null  |
| `last_name` | string  | not null  |
| `email` | string  | not null, indexed, unique |
| `city` | string  |  |
| `city_id` | integer  | not null, indexed |
| `country` | string  |  |
| `password_digest`  | string  | not null  |
| `session_token`  | string   | not null, indexed, unique  |
| `created_at`  |  datetime  | not null  |
| `updated_at`  |  datetime  | not null  |

* index on `email`, unique: true
* index on `city_id`, unique: true
* index on `session_token`, unique: true

