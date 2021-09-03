# Database Schema Outline

### users
| Column          | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key.    |
| `email`           | text      | not null, unique, indexed |
| `password_digest` | text      | not null                  |
| `session_token`   | text      | not null, unique, indexed |
| `first_name`      | text      | not null                  |
| `last_name`       | text      | not null                  |
| `address`       | text      | not null                  |
| `total_capital`   | integer   | not null                  |
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* `has_many` `stock_holdings`
* `has_many` `watchlists`


### stocks
| Column        | data type | details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `ticker_symbol` | text      | not null, unique      |
| `company_name`  | text      | not null, unique      |
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* `has_many` `stock_holdings`

### watchlists
| Column  | data type | details               |
|---------|-----------|-----------------------|
| `id`      | integer   | not null, primary key |
| `user_id` | integer   | not null, foreign key, indexed |
| `name`    | text      | not null, indexed, unique      |
| `stock_ids` |integer | not null, indexed  |
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* `belongs_to` `user`
* `has_many` `stocks`


### stock_holdings
| Column        | data type | details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `user_id`       | integer   | not null, foreign key, indexed |
| `stock_id`      | integer   | not null, foreign key, indexed |
| `price_bought`  | integer   | not null              |
| `shares_bought` | integer   | not null              |
| `price_sold`  | integer     |                       |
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


