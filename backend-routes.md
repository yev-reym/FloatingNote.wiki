# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:user_id` - get user info, will be artist (comments, likes, tracks, username)
+ `PATCH /api/users/:user_id` - edit user info (comments, likes, tracks)
+ `POST /api/users` - sign up a new user

### `session`
+ `POST /api/session` - log in to a new session
+ `DELETE /api/session` - log out of current session

### `tracks`
+ `GET /api/tracks` - get index of tracks (eventually filtered by `data`/`params` if time permits)
+ `GET /api/users/:user_id/tracks` - get index of tracks for a particular user
+ `GET /api/tracks/:track_id` - get a specific track 
+ `POST /api/tracks` - upload/create a new track
+ `PATCH /api/tracks/:track_id` - edit an already existing track
+ `DELETE /api/tracks/:track_id` - delete an uploaded track 

### `comments`
+ `GET /api/tracks/:track_id/comments` - get index of comments for a particular track
+ `GET /api/comments/:comment_id` - get a specific comment
+ `POST /api/tracks/:track_id/comments` - create a comment on a particular track
+ `PATCH /api/comments/:comment_id` - edit a comment
+ `DELETE /api/comments/:comment_id` - delete a comment


### `likes`
+ `POST /api/tracks/:track_id/likes` - like a particular track
+ `DELETE /api/tracks/:track_id/likes` - unlike a particular track
