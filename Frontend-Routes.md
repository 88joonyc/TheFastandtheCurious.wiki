# /login
This page displays a log in form
* GET /login
* POST /login 

# /signup
This page displays a signup form
* GET /signup
* POST /signup

# /
This page displays ten most recent posts and their likes. This page also displays a navigation bar with login/signup or logout buttons. If the logged in user has a post on this page, that post will have an update and delete button. Logged in users can like the posts.
* GET /
* POST /posts/:id/likes
* DELETE /posts/:id/likes


# /posts/new
This page displays a form in which a logged in user can create a new post. This page will also display a navigation bar with a homepage button and logout button.
* POST /posts

# /posts/:id
This page displays an individual post and its associated comments and likes. This page also displays a navigation bar with a homepage button and a login/signup or logout button (depending on logout setting).
Logged in users can like the post and comment on the post on this page. 
If the logged in user owns the post, the page also displays an update post and delete post button. 
If the logged in user owns a comments/ owns comments, an update and delete button will appear on those comments.
* GET /posts/:id
* PUT /posts/:id
* DELETE /posts/:id
* POST /posts/:id/comments
* PUT /posts/:id/comments
* DELETE /posts/:id/comments
* POST /posts/:id/likes
* DELETE /posts/:id/likes

 
