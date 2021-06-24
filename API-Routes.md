This web app uses the following API routes to dynamically update pages

## Post ##
Text = 

## Comments ##
A logged in user may delete one of their own comments, removing it from the list of visible FauxComments without causing a refresh/redirect.
* POST /api/post/:id(\d+)/comments
* PUT or PATCH /api/post/:id(\d+)
* DELETE /api/comments/:id(\d+)


## Likes ##
Markup :  Common text