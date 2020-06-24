### HTML

* `GET / StaticPagesController#root` - homepage with content

### users

* `GET / api/users/:id` - returns user information
* `POST / api/users` - sign up

### session

* `POST / api/session` - log in
* `DELETE / api/session` - log out

### videos

* `GET / api/videos/:id` - returns video page
* `GET / api/videos/:searchItem` - returns video search index page
* `POST / api/videos` - creates a new video
* `DELETE / api/videos/:id` - deletes a video
* `PATCH / api/videos/:id` - edits a video

### comments

* `POST / api/comments` - create a new comment
* `DELETE / api/comments/:id` - delete a comment
* `PATCH / api/comments/:id` - edit a comment

### likes

* `POST / api/likes` - create a new like
* `DELETE / api/likes/:id` - delete a like

### dislikes

* `POST / api/dislikes` - create a new dislike
* `DELETE / api/dislikes/:id` - delete a dislike

### subscribes

* `POST / api/subscribes` - create a new subscribe action through video
* `DELETE / api/subscribes/:id` - remove a subscribe through video