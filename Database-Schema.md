Welcome to the capstone wiki!

***

## `Users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(80)    |     not null |
| email         | string(3, 30) | unique, not null |
| hashedPassword| string.binary | unique, not null |
| created_at    | datetime      |not null          |
| updated_at    | datetime      |not null          |

* username, `unique: true`
* email, `unique: true`

***

## `Thoughts table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| name          | string        |   not null |
| description   | string(255)   |   not null |
| instructions  | Text          |   not null |
| category      | string        |   not null |
| user_id       | integer       |   not null |
| created_at    | datetime      |not null          |
| updated_at    | datetime      |not null          |

* `user_id` references `Users` table

***

## `Reviews table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| rating        | integer       | not null  |
| review        | string        | not null  |
| user_id       | integer       | not null, foreign key  |
| thought_id     | integer       | not null, foreign key  |
| created_at    | datetime      |not null          |
| updated_at    | datetime      |not null          |

* `user_id` references `Users` table
* `thought_id` references `Thought` table

***

***

## `Ingredients table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| name          | string(50)    | not null,   |
| thought_id     | integer       | not null, foreign key  |

* `thought_id` references `recipes` table

***

## `Images table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| name          | string(50)    | not null,   |
| user_id       | integer       | not null, foreign key  |
| thought_id     | integer       | not null, foreign key  |
| created_at    | datetime      | not null    |
| updated_at    | datetime      | not null    |

* `user_id` references `users` table
* `thought_id` references `thoughts` table

***

![Untitled (8)](https://user-images.githubusercontent.com/97649189/173986204-4d8e1b65-bfe1-489a-9714-ac5bf02afe84.png)

 