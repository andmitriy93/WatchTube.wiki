## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /users` - create account 
+ `PATCH /users/:userId` - updates the related user's profile
+ `GET /users/:userId` - returns the related account
+ `DELETE /users/:userId` - delete account

### video
+ `GET /videos` - index
+ `GET /videos/videoId` - show

### `session`
+ `POST /session` - log in
+ `DELETE /session` - log out

### `likes`
+ `POST /likes` - create a like
+ `DELETE /likes/likeId` - dislike 

### `comments`
+ `POST /comments` - add a comment to the video
+ `GET /comments` - returns all comments that user left
+ `PATCH /comments/commentId` - update the comment
+ `DELETE /comments/:commentId` - remove a user's comment