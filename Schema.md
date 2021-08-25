# Database Schema Outline

### Users
| Column          | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   |   not null, primary key   |
| password_digest | text      | not null                  |
| email           | text      | not null, unique          |
| session_token   | text      | not null, unique, indexed |
| first_name      | text      | not null                  |
| last_name       | text      | not null                  |

