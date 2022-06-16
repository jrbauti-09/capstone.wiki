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

## `Recipes table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| name          | string        |   not null |
| description   | string(255)   |   not null |
| instructions  | Text          |   not null |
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
| recipe_id     | integer       | not null, foreign key  |
| created_at    | datetime      |not null          |
| updated_at    | datetime      |not null          |

* `user_id` references `Users` table
* `recipe_id` references `Recipe` table

***

## `Categories table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| name          | string(50)    | not null, unique |
| recipe_id     | integer       | not null, foreign key |

* `recipe_id` references `Recipe` table

***

## `Ingredients table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| name          | string(50)    | not null,   |
| recipe_id     | integer       | not null, foreign key  |

* `recipe_id` references `recipes` table

***

## `Images table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| name          | string(50)    | not null,   |
| user_id       | integer       | not null, foreign key  |
| recipe_id     | integer       | not null, foreign key  |
| created_at    | datetime      | not null    |
| updated_at    | datetime      | not null    |

* `user_id` references `users` table
* `recipe_id` references `recipes` table

***
![Untitled (7)](https://user-images.githubusercontent.com/97649189/173985970-919b545b-b4ed-49fc-ae24-a71bceaae1e5.png)

 