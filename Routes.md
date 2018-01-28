# Routes

## Front-End Routes
* /#/login
* /#/signup
* /#/dashboard (Once Signed On)
* /#/user/:user_id
* /#/dashboard/user/:user_id/post
* /#/dashboard/search

## API Endpoints

### Session
* `GET api/session` :: Login
* `DELETE api/session` :: Logout

### Post

* `GET api/user/:user_id/post` :: Retrieve User Post (for FeedIndexItems)
* `POST api/user/:user_id/post` :: Upload Post
* `PATCH/PUT api/user/:user_id/post/:post_id` :: Edit/Update a post

### User

* `GET api/user/:user_id` :: Retrieve User Information // Use this for Search too.
* `POST api/user/:user_id` :: Create New User
* `DELETE api/user/:user_id` :: Delete User :(

### Real Time Sport Scores

* `GET api/sport/` :: Retrieve Score Information
* `PATCH/PUT api/sport/:sport_id` :: Update the score for the next day
