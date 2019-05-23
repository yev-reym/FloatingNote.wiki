```js
{
  entities: {
    users: {
      1:  {
         id: 1,
         username: "username1",
         email: "email1",
         imgUrl: "assets/images/img_url",
         uploadedTracks: [1,2,3,4,5],
         likedTracks: [45,200,60,9],
         commentedTracks: []
      },
      2: {
         id: 2,
         username: "username2",
         email: "email2",
         imgUrl: "assets/images/img_url",
         uploadedTracks: [10,11,12,18],
         likedTracks: [99,200,60,4]
         commentedTracks: [4,19]
      },
    },
    tracks: {
      4: {
        id: 4,
        title: "song title",
        description: "description",
        imgUrl: "assets/images/img_url",
        trackUrl: "assets/songs/song_url",
        uploaderId: 1,
        comments: [2,5,6],
        likedUsers: [2, 20,43],
        numLikes: 3,
        isLiked: true,
        private: false    
      },
      5: {
        id: 5,
        title: "song title",
        description: "description",
        imgUrl: "assets/images/img_url",
        trackUrl: "assets/songs/song_url",
        uploaderId: 1,
        comments: [],
        likedUsers: [],
        numLikes: 0,
        isLiked: false,
        private: true    
      }
    },
    trackComments: {
      1: {
        id: 1,
        body: "This song bangs bro!",
        userId: 2,
        trackId: 4,
        trackLocation: 02:37,
        creationTime: 2019-05-17
      }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect Username or Password"],
    signup: ["Incorrect input for username/email/password"],
    trackForm: ["Track file required"],
    commentForm: ["Comment body cannot be blank!"]
  },
  session: { 
     currentUser: {
          id: 2,
          username: "username2",
          imageUrl: "myNameIsJeff.jpg"
     }
  }
}
```