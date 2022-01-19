[Database Diagram](https://dbdiagram.io/d/61e751f3bb7a646986fa5ca0)

![Database Diagram](https://i.imgur.com/ZCCWIPA.png)

***

## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| first_name      | varchar   | not null              |
| last_name       | varchar   | not null              |
| username        | varchar   | not null, unique      |
| email           | varchar   | not null, unique      |
| profile_pic     | varchar   |                       |
| lat             | decimal   |                       |
| lng             | decimal   |                       |
| hashedPassword  | bytea     | not null, unique      |
| housing_type    | varchar   |                       |
| first_pet       | boolean   |                       |
| other_pets      | varchar   |                       |
| created_at      | timestamp |                       |

## Organizations
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| profile_pic     | varchar   |                       |
| name            | varchar   | not null, unique      |
| email           | varchar   | not null, unique      |
| description     | varchar   | not null              |
| lat             | decimal   |                       |
| lng             | decimal   |                       |
| hashedPassword  | bytea     | not null, unique      |
| created_at      | timestamp |                       |


## Pet_Posts
| column            | data type | details                |
|-------------------|-----------|------------------------|
| id                | integer   | not null, primary key  |
| organization_id   | integer   | not null, foreign key  |
| type              | varchar   | not null               |
| name              | varchar   | not null               |
| sex               | varchar   | not null               |
| age               | varchar   | not null               |
| color             | varchar   | not null               |
| breed             | varchar   | not null               |
| pic_url1          | varchar   | not null               |
| pic_url2          | varchar   | not null               |
| pic_url3          | varchar   | not null               |
| characteristics   | varchar   | not null               |
| vaccination_status| varchar   | not null               |
| bio               | varchar   | not null               |
| question1         | varchar   |                        |
| question2         | varchar   |                        |
| question3         | varchar   |                        |
| created_at        | timestamp |                        |


## applications
| column       | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| pet_post_id  | integer   | not null, foreign key |
| user_id      | integer   | not null, foreign key |
| answer1      | varchar   |                       |
| answer2      | varchar   |                       |
| answer3      | varchar   |                       |
| status       | varchar   |                       |
| created_at   | timestamp |                       |



* `user_id` references `users` table
* `organization_id` references `organizations` table
* `pet_post_id` references `pet_posts` table