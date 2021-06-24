This web app uses the following API routes to dynamically update pages

## Comments ##
A logged in user may delete one of their own comments, removing it from the list of visible comments without causing a refresh/redirect.
* POST /api/post/:id(\d+)/comments
* PUT or PATCH /api/post/:id(\d+)
* DELETE /api/comments/:id(\d+)


## Likes ##
A logged in user can like or unlike a post or comment with visible confirmation without causing a refresh/redirect.
* POST /api/post/:id/likes
* POST /api/comments/:id/likes
* DELETE /api/post/:id/likes
* DELETE /api/comments/:id/likes