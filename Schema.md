![Screenshot_2021-02-22_06-17-33](https://user-images.githubusercontent.com/69159732/108707615-eb54ee80-74d5-11eb-9374-5eda90634483.png)

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| fullName       | varchar   | not null              |
| email          | email     | unique, not null      |
| hashedPassword | varchar   | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* Users `belongsToMany` `Crypto` through `Portfolio` association 
* Users `belongsToMany` `Crypto` through `Watchlist` association  


## Crypto

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| Name        | varchar   | not null              |
| description | text      |                       |
| abrv_name   | varchar   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* Crypto `belongsToMany` `Users` through `Portfolio` association  
* Crypto `belongsToMany` `Users` through `Watchlist` association

## Portfolio

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| user_id        | integer   | not null              |
| # of shares    | integer   | not null              |
| buying Price   | integer   | not null              |
| crypto_id      | integer   |                       |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* `user_id` references `Users` table
* `crypto_id` references `Users` table

## Watchlist

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| user_id     | integer   | not null              |
| crypto_id   | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `user_id` references `Users` table
* `crypto_id` references `Crypto` table

