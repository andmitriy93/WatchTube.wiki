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
      1: {
        id: 1,
        user_id: 11,
        video_id: 4,
      }
      2: {
        id: 2,
        user_id: 25,
        video_id: 10,
      }
      3: {
        id: 3,
        user_id: 25,
        video_id: 7,
      }
     },

    video: {
       4: {
        id: 4,
        title: 'Cute kittens',
        author_id: 11,
      },
       7: {
        id: 7,
        title: 'What to do if your cat zooming',
        author_id: 25,
      },
      10: {
        id: 10,
        title: 'Love all animals',
        author_id: 11,
      },
     }

    users: {
      11: {
        id: 11,
        username: "meow_mama",
        email: meow@gmail.com      
      },
      25: {
        id: 25,
        username: "catLover",
        email: catLover@yahoo.com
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