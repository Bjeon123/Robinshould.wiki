# Database Schema Outline

### users
| Column          | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key.    |
| `email`           | string      | not null, unique, indexed |
| `password_digest` | string      | not null                  |
| `session_token`   | string      | not null, unique, indexed |
| `first_name`      | string      | not null                  |
| `last_name`       | string      | not null                  |
| `address`       | string       | not null                  |
| `total_capital`   | integer   | not null                  |
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* `has_many` `stock_holdings`
* `has_many` `watchlists`


### stocks
| Column        | data type | details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `ticker_symbol` | string       | not null, unique      |
| `company_name`  | string       | not null, unique      |
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* `has_many` `stock_holdings`

### watchlists
| Column  | data type | details               |
|---------|-----------|-----------------------|
| `id`      | integer   | not null, primary key |
| `user_id` | integer   | not null, foreign key, indexed |
| `name`    | string       | not null, indexed, unique      |
| `stock_ids` |integer | not null, indexed  |
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* `belongs_to` `user`
* `has_many through` `stocks`

### watchlist_joins
| Column  | data type | details               |
|---------|-----------|-----------------------|
| `id`      | integer   | not null, primary key |
| `watchlist_id` | integer   | not null, foreign key, indexed |
| `stock_id`    | integer      | not null, foreign key, indexed|
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* `belongs_to` `watchlist`
* `belongs_to` `stock`

### stock_holdings
| Column        | data type | details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `user_id`       | integer   | not null, foreign key, indexed |
| `stock_id`      | integer   | not null, foreign key, indexed |
| `price_bought`  | float    | not null              |
| `shares_bought` | float    | not null              |
| `price_sold`  | float     |                       |
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* `belongs_to` `user`

### portfolios
| Column  | data type | details               |
|---------|-----------|-----------------------|
| `id`      | integer   | not null, primary key |
| `user_id` | integer   | not null, foreign key, indexed |
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* `indexed on` `[user_id, id]`


