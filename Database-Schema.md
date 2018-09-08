## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `email`           | string    | not null, unique          |
| `zip_code`        | integer   | not null                  |
| `birthday`        | date      |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ has many `reviews`
+ has many `businesses`
+ has one `photo`



## `business`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `owner_id`           | integer   |                                |
| `name`               | text      | not null                       |
| `address`            | string    | not null, indexed              |
| `hours`              | integer   | not null                       |
| `phone_number`       | string    | not null                       |
| `website`            | string    | not null                       |
| `city`               | string    | not null, indexed              |
| `state`              | string    | not null, indexed              |
| `zip_code`           | integer   | not null, indexed              |
| `business_category_id`| integer  | not null, indexed              |
| `latitude`           | float     | not null                       |
| `longitude`          | float     | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `address`, `city`, `state`, `zip_code`, `business_category_id`
+ belongs to `owner`
+ belongs to `business category`
+ has many `photos`
+ has many `reviews`



## `review`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `business_id`     | integer   | not null, indexed, foreign key |             
| `rating`          | integer   | not null                       |             
| `body`            | text      | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `business_id` references `business`
+ index on `[:business_id, :user_id]`
+ index on `:user_id`
+ belongs to `user`
+ belongs to `business`



## `business category`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `category`        | string    | not null                       |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `:category`
+ has many `businesses`



## `photos`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `business_id`     | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `business_id` references `business`
+ index on `:business_id`
+ index on `:user_id`
+ belongs to `user`
+ belongs to `business`