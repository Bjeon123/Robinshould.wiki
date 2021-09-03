# Database Schema Outline

### Users
| Column          | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key.    |
| `email`           | text      | not null, unique, indexed |
| `password_digest` | text      | not null                  |
| `session_token`   | text      | not null, unique, indexed |
| `first_name`      | text      | not null                  |
| `last_name`       | text      | not null                  |
| `total_capital`   | integer   | not null                  |
| `created_at`    | date      | not null     |
| `updated_at`    | date      | not null     |
* indexed on email, unique
* indexed on session token unique

### Stocks
| Column        | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| ticker_symbol | text      | not null, unique      |
| company_name  | text      | not null, unique      |
| created_at    | date      | not null     |
| updated_at    | date      | not null     |
* Stock can belong to a watchlist
* Stocks must have a ticker and a company name that are unique

### Watchlists
| Column  | data type | details               |
|---------|-----------|-----------------------|
| id      | integer   | not null, primary key |
| user_id | integer   | not null, foreign key, indexed |
| name    | text      | not null, indexed, unique      |
| stock_ids |integer | not null, indexed  |
* Name of watchlist will be indexed with user_id, because users cannot have more than one watchlist with the same name
* user_id references the user that the watchlist belongs to


### Stock Holding
| Column        | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| stock_id      | integer   | not null, foreign key |
| price_bought  | integer   | not null              |
| shares_bought | integer   | not null              |
| price_sold  | integer   | not null              |
* Stocks can be held by a user that has a price bought at 
* user_id refers to the owner of the stock
* Number of shares owned is required 

### Portfolio
| Column  | data type | details               |
|---------|-----------|-----------------------|
| id      | integer   | not null, primary key |
| user_id | integer   | not null, foreign key |
| stock_ids |integer | not null, indexed  |
* Each user has only one portfolio 
* user_id refers to the portfolio owner


