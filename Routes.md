# Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information 
* `POST /api/users` - sign up
* `GET /api/users/:id` - get individual's profile page
* `GET /api/users/:id/questions` - get individual's questions
* `GET /api/users/:id/answers` - get individual's answers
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
* `GET /api/answer/:id` - return an answer 
* `POST /api/question/:question_id/answers` - creates an answer
* `PATCH /api/answer/:id` - edit an answer
* `DELETE /api/answer/:id` - delete an answer 
### `topics` 
* `GET /api/topics` - get relevant topics
* `GET /api/topic/:id` - return a topic
* `POST /api/topics` - creates a new topic
* `DELETE /api/topics/:id` - delete a topic
### `replies` (bonus)
* `GET /api/replies` - get relevant replies
* `GET /api/reply/:id` - return a reply
* `POST /api/answer/:answer_id/replies` - creates a reply
* `PATCH /api/reply/:id` - edit a reply
* `DELETE /api/reply/:id` - delete a reply

## Frontend Routes 
* `/signup`
* `/login`
* `/main` - homepage, with questions and answers
* `/answer` -questions index page
* `/questions/:question_id` - question show with answers to question
* `/topics/:topic_id` - topic show with questions of that topic
* `/profile/:user_id` - user show page 
* `/profile/:user_id/questions` - user show page with questions
* `/profile/:user_id/answers` - user show page with answers
