# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `cars`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `year`            | integer   | not null,                      |  
| `make`            | string    | not null,                      |  
| `model`           | string    | not null,                      |  
| `description`     | string    | not null,                      |
| `mpg`             | float     | not null,                      |
| `mpg-city`        | float     | not null,                      |
| `mpg-highway`     | float     | not null,                      |
| `0-60`            | float     | not null,                      | 
| `price`           | float     | not null,                      |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       | 

  
## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `car_id`             | integer   | not null, indexed, foreign key |
| `upvotes`            | integer   | not null                       |
| `user_rating`        | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`  
+ `car_id` references `cars` 

## `upvotes`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null                  |
| `review_id`       | integer   | not null                  |
| `img_url`         | string    | not null                  |             
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ `user_id` references `users`  
+ `review_id` references `reviews` 

