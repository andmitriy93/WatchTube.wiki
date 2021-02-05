## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /users` - create account 
+ `GET /users/:userId` - returns the related account
+ `DELETE /users/:userId` - delete account

### `session`
+ `POST /session` - log in
+ `DELETE /session` - log out

### `profiles`
+ `POST /profiles` - create user's profile 
+ `GET /profiles` - returns the user's profiles
+ `GET /profiles/:profileId` - returns the related user's profile
+ `PATCH /profiles/:profileId` - updates the related user's profile
+ `DELETE /profiles/:profileId` - delete a user's profile

### `likes`
+ `GET /likes` - returns all likes
+ `DELETE /likes/likeId` - dislike 

### `comments`
+ `POST /mylist` - add a movie to user profile's list
+ `GET /comments` - returns all comments that user left
+ `DELETE /comments/:commentId` - remove a user's comment