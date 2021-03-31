# Postgres Database Schema

### **`users`**
| **column name**       | **data type** | **details**                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `location`        | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### **`businesses`**
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `name`       | string    | not null, indexed.        |
| `address`    | string    | not null                  |
| `rating`     | real      | not null                  |
| `website`    | string    |                           |
| `hours`      | string    |                           |
| `category`   | string    | not null                  |
| `tags`       | string    | not null                  |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |
* index on `name`

### **`reviews`**
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `rating`      | integer   | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `business_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `author_id` references `users`
* `business_id` references `businesses`
* index on `[:author_id, :business_id], unique: true`


