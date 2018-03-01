# Database Schema

### 1. _Users_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|     username  | string      | not null, unique, indexed|
| profile_img   | string      | not null                 |
|password_digest| string      | not null                 |
|session_token  | string      | not null, unique, indexed|
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 


  * has_many questions 
  * has_many answers 
  * has_many known_topics 
  * has_many followers (bonus)
  * has_many followings (bonus)
  * has_many replies (bonus)

### 2. _Questions_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|     title     | string      | not null                 |
| user_id       | integer     | not null, foreign key, indexed|
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 
  * belongs_to user
  * has_many answers
  * has_many topics 

### 3. _Answers_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|     body      | string      | not null                 |
| user_id       | integer     | not null, foreign key, indexed|
| question_id   | integer     | not null, foreign key, indexed|
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 
  * belongs_to question 
  * belongs_to user
  * has_many replies(bonus) 

### 4. _Topics_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|     tag       | string      | not null                 |
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 
  * has_many questions

### 5. _JoinTable for Questions to Topics(Taggings)_ 
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
| question_id   | integer     | not null, foreign key, indexed|
| topic_id      | integer     | not null, foreign key, indexed|
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 
  * belongs_to question 
  * belongs_to topic

### 6. _Replies(bonus)_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|     body      | string      | not null                 |
| user_id       | integer     | not null, foreign key, indexed|
| answer_id     | integer     | not null, foreign key, indexed|
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 
  * belongs_to user
  * belongs_to answers

### 7. _SelfJoinTable for Followings (Followings)(bonus)_
|  column name  | date type   | detail                   |
| ------------- |-------------| -------------------------|
|     id        | integer     | not null, primary key    |
|     body      | string      | not null                 |
| follower_id   | integer     | not null, foreign key, indexed|
| followed_id   | integer     | not null, foreign key, indexed|
| created_at    | datetime    | not null                 |
| updated_at    | datetime    | not null                 | 
  * belongs_to user1(follower_id)
  * belongs_to user2(followed_id)