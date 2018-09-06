## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `review_count`    | integer   | not null, indexed, unique |
| `img_url`         | string    | optional                  |   
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`

## `business`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `owner_id`           | integer   | optional, foreign_key          |
| `name`               | text      | not null                       |
| `address`            | string    | not null, indexed              |
| `phone_number`       | string    | not null                       |
| `city`               | string    | not null, indexed              |
| `state`              | string    | not null, indexed              |
| `zip_code`           | integer   | not null, indexed              |
| `stars`              | integer   | not null                       |
| `review_count`       | integer   | not null                       |
| `hours`              | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `owner_id` references `users`  
+ index on `address`, `city`, `state`, `zip_code`, `owner_id`

## `review`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `business_id`     | integer   | not null, indexed, foreign key |             
| `body`            | text      | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `business_id` references `business`
+ index on `[:business_id, :user_id]`
+ index on `:user_id`


## `photos`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `business_id`     | integer   | not null, indexed, foreign key |     
| `img_url`         | string    | not null                       |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `business_id` references `business`
+ index on `:business_id`
+ index on `:user_id`
