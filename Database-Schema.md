# Database Schema

### 1. _Users_
  * has_many questions 
  * has_many answers 
  * has_many known_topics 
  * has_many followers (bonus)
  * has_many followings (bonus)

### 2. _Questions_
  * belongs_to user
  * has_many answers
  * has_many topics 

### 3. _Answers_
  * belongs_to question 
  * belongs_to user 

### 4. _Topics_
  * has_many questions

### 5. _JoinTable for Questions to Topics_ 
