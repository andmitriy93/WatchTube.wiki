```js
entities: {
    comments: {
      1: {
        id: 1,
        body: "Cute kittens",
        authorId: 11,
        videoId: 4,

      },
      2: {
        id: 2,
        body: "Cats better than dogs",
        authorId: 25,
        videoId: 10,

      },
      3: {
        id: 3,
        body: "Dogs are the best!!!",
        authorId: 11,
        videoId: 7,

      }
    },
    
    likes: {
      



    users: {
      11: {
        id: 11,
        username: "meow_mama",      
      },
      25: {
        id: 25,
        username: "catLover",
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    CommentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
```