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
| `mpg`             | string    | not null,                      |
| `mpg-city`        | string    | not null,                      |
| `mpg-highway`     | string    | not null,                      |
| `0-60`            | string    | not null,                      | 
| `price`           | string    | not null,                      |           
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