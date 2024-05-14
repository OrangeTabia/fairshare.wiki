# Database Schema

![image](https://github.com/OrangeTabia/Python-Project/assets/131227932/f2eaa60f-c755-4708-bf18-d83488ddb5c0)

## `Users`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| email       | string    | not null, unique      |
| password    | string    | not null              |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `Friends Expenses`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| payer_id    | integer   | not null, foreign key |
| receiver_id | integer   | not null, foreign key |
| description | string    | not null              |
| amount_owed | integer   | not null              |
| expense_date| datetime  | not null              |
| settled     | boolean   | default value = False |
| notes       | string    |                       |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* payer_id owes the money 

## `Expense Payments`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| expense_id  | integer   | not null, foreign key |
| user_id     | integer   | not null, foreign key |
| amount_payed| integer   | not null              |
| payment_date| datetime  | not null              |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `Comments`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| expense_id  | integer   | not null, foreign key |
| comment     | string    |                       |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `Friends`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| friend_id   | integer   | not null, foreign key |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## BONUS

## `Groups`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| creator_id  | integer   | not null, foreign key |
| group_name  | string    | not null              |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `Group Memberships`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| group_id    | integer   | not null, foreign key |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `Group Expense Memberships`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| expense_id  | integer   | not null, foreign key |
| is_receiving| boolean   | not null              |
| amount      | integer   | not null              |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `Group Expenses`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| group_id    | integer   | not null, foreign key |
| description | string    | not null              |
| amount      | integer   | not null              |
| expense_date| datetime  | not null              |
| settled     | boolean   | default value = False |
| notes       | string    |                       |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `Group Expense Payments`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| expense_id  | integer   | not null, foreign key |
| user_id     | integer   | not null, foreign key |
| amount_payed| integer   | not null              |
| payment_date| datetime  | not null              |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* separate from payments due to potentially conflicting expense_ids