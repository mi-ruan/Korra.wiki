# Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information 
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out 
### `questions`
* `GET /api/questions` - get relevant questions
* `GET /api/question/:id` - return a question 
* `POST /api/questions` - creates a question 
* `PATCH /api/question/:id` - edit a question
* `DELETE /api/question/:id` - delete a question 
### `answers`
* `GET /api/answers` - get relevant answers
* `GET /api/answer/:id` - return an answer 
* `POST /api/question/:question_id/answers` - creates an answer
* `PATCH /api/answer/:id` - edit an answer
* `DELETE /api/answer/:id` - delete an answer 
### `topics` 
* `GET /api/topics` - get relevant topics
* `GET /api/topic/:id` - return a topic
### `replies` (bonus)
* `GET /api/replies` - get relevant replies
* `GET /api/reply/:id` - return a reply
* `POST /api/answer/:answer_id/replies` - creates a reply
* `PATCH /api/reply/:id` - edit a reply
* `DELETE /api/reply/:id` - delete a reply

## Frontend Routes 
* 


