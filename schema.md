### `users`

| **Column Name**     | **Data Type** |      Details      |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

---
### `categories`

| **Column Name** | **Data Type** | **Details**         |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| category_name | string    | not null, indexed, unique |
| created_at    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |
 
* index on `category_name, unique: true`

---
### `items`

| **Column Name**     | **Data Type** | Details               |
|---------------|-----------|---------------------------------|
| id            | integer   | not null, primary key           |
| item_name     | string    | not null, indexed, unique       |
| seller_name   | string    | not null, indexed, unique       |
| description   | string    | not null                        |
| price         | integer   | not null                        |
| category_id   | integer   | not null, indexed, foreign key  |
| created_at    | datetime  | not null                        |
| updated_at    | datetime  | not null                        |

* `category_id` references `categories` 
* index on `category_id, unique: true`
* index on `item_name, unique: true` 
* index on `seller_name, unique: true`

---
### `cart_items`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| quantity    | integer   | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| item_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `item_id` references `items`
* index on `[:user_id, :item_id], unique: true`

----
### `reviews`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| rating      | integer   | not null                       |
| title       | string    | not null                       |
| body        | text      | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| item_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `author_id` references `users`
* `item_id` references `items`
* index on `[:author_id, :item_id], unique: true`