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
  * belongs_to user
  * has_many answers
  * has_many topics 

### 3. _Answers_
  * belongs_to question 
  * belongs_to user
  * has_many replies(bonus) 

### 4. _Topics_
  * has_many questions

### 5. _JoinTable for Questions to Topics(Taggings)_ 
  * belongs_to question 
  * belongs_to topic

### 6. _Replies(bonus)_
  * belongs_to user
  * belongs_to answers

### 7. _SelfJoinTable for Followings (Followings)(bonus)_
  * belongs_to user1(follower)
  * belongs_to user2(followed)