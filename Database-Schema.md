# Postgres Database Schema
## users
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* indexed on `email, unique: true`
* indexed on `session_token, unique: true`
* `has_many reviews`
* `has_many cart_items`

## products
| column name                         | data type | details                   |
|-------------------------------------|-----------|---------------------------|
| `id`                                | integer   | not null, primary key     |
| `name`                              | string    | not null, indexed         |
| `price`                             | float     | not null                  |
| `category` (ex: womens)             | string    | not null                  |
| `subcategory` (ex: shirts, shorts)  | string    | not null                  |
| `details`                           | array     | not null                  |
| `description`                       | string    | not null                  |
| `colours`                           | array     | not null                  |
| `sizes`                             | array     | not null                  |
| `featured_product`                  | boolean   | not null                  |
| `created_at`                        | datetime  | not null                  |
| `updated_at`                        | datetime  | not null                  |
* indexed on `name`
* `has_many reviews`
* `has_many carts`

## cart_items
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign_key |
| `product_id` | integer   | not null, indexed, foreign_key |
| `quantity`   | integer   | not null                       |
| `colour`     | string    | not null                       |
| `size`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references users
* `product_id` references products
* indexed on `user_id`
* indexed on `product_id`
* `belongs_to user`
* `belongs_to product`

## reviews
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign_key |
| `product_id` | integer   | not null, indexed, foreign_key |
| `rating`     | integer   | not null                       |
| `title`      | string    | not null                       |
| `review_body`       | string    | not null                       |
| `body_type`  | string    |                                |
| `workout_occasion`  | string    |                         |
| `size_purchased`  | string    |                           |
| `usual_size`  | string    |                               |
| `fit`  | string    |                                      |
| `nickname`   | string    | not null                       |
| `email`      | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references users
* `product_id` references products
* indexed on `user_id`
* indexed on `product_id`
* `belongs_to user`
* `belongs_to product`