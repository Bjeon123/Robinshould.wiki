# Database Schema Outline

### Users
| Column          | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key,indexed   |
| password_digest | text      | not null                  |
| email           | text      | not null, unique          |
| session_token   | text      | not null, unique, indexed |
| first_name      | text      | not null                  |
| last_name       | text      | not null                  |
* indexed on session

### Watchlist
| Column  | data type | details               |
|---------|-----------|-----------------------|
| id      | integer   | not null, primary key |
| user_id | integer   | not null, foreign key |
| name    | text      | not null, unique      |

### Stock
| Column        | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| watchlist_id  | integer   | foreign key           |
| ticker_symbol | text      | not null, unique      |
| company_name  | text      | not null, unique      |

### Stock Holding
| Column        | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| stock_id      | integer   | not null, foreign key |
| price_bought  | integer   | not null              |
| shares_bought | integer   | not null              |

### Portfolio
| Column  | data type | details               |
|---------|-----------|-----------------------|
| id      | integer   | not null, primary key |
| user_id | integer   | not null, foreign key |

