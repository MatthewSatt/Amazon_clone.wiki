![Screen Shot 2022-02-14 at 3 51 00 PM](https://user-images.githubusercontent.com/85750283/166891641-414b3449-d510-4cab-b755-18851e006e4c.png)

## Users

---

| Column Name     | Data Type | Constraints            |
|-----------------|-----------|------------------------|
| id              | integer   | pk NOT NULL            |
| username        | varchar   | unique NOT NULL        |
| email           | varchar   | unique NOT NULL        |
| isPrime         | boolean   | default=false NOT NULL |
| hashed_password | varchar   | NOT NULL               |


## Products

---

| Column Name | Data Type | Constraints |
|-------------|-----------|-------------|
| id          | integer   | pk NOT NULL |
| type_id     | integer   | fk NOT NULL |
| name        | varchar   | NOT NULL    |
| description | text      | NOT NULL    |
| price       | float     | NOT NULL    |
| image       | varchar   |             |
| created_at  | timestamp |             |
| updated_at  | timestamp |             |



## Reviews

| Column Name | Data Type | Constraints |
|-------------|-----------|-------------|
| id          | integer   | pk NOT NULL |
| user_id     | integer   | fk NOT NULL |
| product_id  | integer   | fk NOT NULL |
| title       | varchar   | NOT NULL    |
| body        | text      | NOT NULL    |
| rating      | integer   | NOT NULL    |
| created_at  | timestamp |             |
| updated_at  | timestamp |             |


## Orders

| Column Name | Data Type | Constraints |
|-------------|-----------|-------------|
| id          | integer   | pk NOT NULL |
| user_id     | integer   | fk NOT NULL |
| product_id  | integer   | fk NOT NULL |
| created_at  | timestamp |             |
| updated_at  | timestamp |             |


## Types

| Column Name | Data Type | Constraints |
|-------------|-----------|-------------|
| id          | integer   | pk NOT NULL |
| name        | varchar   |    NOT NULL |


## Carts 

| Column Name | Data Type | Constraints |
|-------------|-----------|-------------|
| id          | integer   | pk NOT NULL |
| user_id     | integer   | fk NOT NULL |
| product_id  | integer   | fk NOT NULL |
| created_at  | timestamp |             |
| updated_at  | timestamp |             |




