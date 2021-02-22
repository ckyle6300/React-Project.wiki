![Screenshot_2021-02-22_06-17-33](https://user-images.githubusercontent.com/69159732/108707615-eb54ee80-74d5-11eb-9374-5eda90634483.png)

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| fullName       | varchar   | not null              |
| picture        | url       |                       |
| email          | email     | unique, not null      |
| hashedPassword | varchar   | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* Sequelize `belongsToMany` `Crypto` through `Portfolio` association 
* Sequelize `belongsToMany` `Crypto` through `Watchlist` association  


## Crypto

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| Name        | varchar   | not null              |
| description | text      |                       |
| abrv_name   | varchar   | not null              |
| price       | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* Sequelize `belongsToMany` `Users` through `Portfolio` association  
* Sequelize `belongsToMany` `Users` through `Watchlist` association

## Portfolio

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| user_id        | integer   | not null              |
| amount         | integer   | not null              |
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

