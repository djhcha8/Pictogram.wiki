# Routes

# HTML
* GET / StaticPagesController#root

# API Endpoints
## Users
* GET /api/users - user search
* GET /api/users/:id - returns a specific user
* POST /api/users - new user
* PATCH /api/users/:id - update user information (name, personal quotes)
* DELETE /api/users/:id - delete a user

## Session
* POST /api/session - log in
* DELETE /api/session - log out

## Posts
* GET /api/posts - returns posts based on the data/params
* GET /api/posts/:id - return specific posts
* POST /api/posts - creates a new post
* PATCH /api/posts/:id - updates a post
* DELETE /api/posts/:id - deletes a post

## Comments
* GET /api/posts/:id/comments - show all comments for a specific post
* GET /api/comments/:id - show specific comments
* POST /api/posts/:id/comments - create a new commment
* PATCH /api/comments/:id - update a comment
* DELETE /api/comments/:id - delete a comment

# Front End Routes
* /login
* /signup
* /posts
* /posts/new
* /posts/:id
* /posts/:id/edit
* /users/:userId
* /users/:userId/edit
