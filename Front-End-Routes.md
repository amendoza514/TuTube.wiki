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
* `GET / api/user/:user_id/videos` - returns all videos under a user
* `POST / api/videos` - creates a new video
* `DELETE / api/videos/:id` - deletes a video
* `PATCH / api/videos/:id` - edits a video

### comments

* `POST / api/videos/:video_id/comments` - create a new comment
* `DELETE / api/videos/:video_id/comments/:id` - delete a comment
* `PATCH / api/videos/:video_id/comments/:id` - edit a comment

### likes

* `POST / api/videos/:video_id/likes` - create a new video like
* `DELETE / api/videos/:video_id/likes/:id` - delete a video like
* `POST / api/videos/:video_id/comments/:comment_id/likes` - create a new comment like
* `DELETE / api/videos/:video_id/comments/:comment_id/likes/:id` - delete a comment like

### subscribe

* `POST / api/videos/:uploader_id/subscribe` - create a new subscribe action through video
* `DELETE / api/videos/:uploader/subscribe/:id` - remove a subscribe through video