## Users

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| first_name    | varchar   | not null              |
| last_name     | varchar   | not null              |
| password_hash | varchar   | not null              |
| email         | varchar   | not null, unique      |


## Posts

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| title       | varchar   | not null              |
| textField   | text      | not null              |

* userId references Users table


## TopicFollows

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| topicId     | integer   | not null, foreign key |

* userId references Users table
* topicId references Topics table

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| name        | varchar   | not null              |   |   |



##postsTopics
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| postId      | integer   | not null, foreign key |
| topicId     | integer   | not null, foreign key |