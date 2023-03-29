## Backend Routes 

`users`
+ `GET /api/users` - returns all users
+ `GET /api/user/:id` - returns a single user
+ `POST /api/users` - Create a user 
+ `PATCH /api/users/:id` -Edit a user 

`sessions`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

`posts`
+ `GET /api/posts/` get all posts
+ `GET /api/posts/:id` get a specific post
+ `POST /api/posts/` create a post
+ `PATCH /api/posts/:id` update a post
+ `DELETE /api/posts/:id` remove a post

`likes`
+ `POST /api/likes` create/add a like
+ `DELETE /api/likes/:id` remove a like

`comments`
+ `POST /api/comments` create a comment
+ `PATCH /api/comments/:id` update a comment
+ `DELETE /api/comments/:id` remove a comment

`friends`
+ `POST /api/friends` add a friend
+ `DELETE /api/friends/:id` remove/unfriend