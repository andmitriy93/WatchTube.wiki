## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /users` - create account 
+ `PATCH /users/:userId` - updates the related user's profile
+ `GET /users/:userId` - returns the related account
+ `DELETE /users/:userId` - delete account

### `session`
+ `POST /session` - log in
+ `DELETE /session` - log out

### `likes`
+ `DELETE /likes/likeId` - dislike 

### `comments`
+ `POST /mylist` - add a movie to user profile's list
+ `GET /comments` - returns all comments that user left
+ `DELETE /comments/:commentId` - remove a user's comment