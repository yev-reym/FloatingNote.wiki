```js
{
  entities: {
    users: {
      1:  {
         id: 1,
         username: "username1",
         email: "email1",
         imgUrl: "img_url",
         uploadedTracksIds: [1,2,3,4,5],
         likedTracksIds: [45,200,60,9],
         commentIds: []
      },
      2: {
         id: 2,
         username: "username2",
         email: "email2",
         imgUrl: "img_url",
         uploadedTracksIds: [10,11,12,18],
         likedTracksIds: [99,200,60,4]
         commentIds: [4,19]
      },
    },
    tracks: {
      4: {
        id: 4,
        title: "song title",
        uploaderId: 1,
        commentIds: [2,5,6],
        likerIds: [2, 20,43],
        numLikes: 3
      },
      5: {
        id: 5,
        title: "song title",
        uploaderId: 1,
        commentIds: [],
        likerIds: [],
        numLikes: 0
      }
    },
    comments: {
      1: {
        id: 1,
        body: "This song bangs bro!",
        parentId: null
        userId: 2,
        trackId: 4,
        trackLocation: 02:37,
        creationTime: 2019-05-17
      },
      4: {
        id: 4,
        body: "You're right, this ma jam!",
        parentId: 1
        userId: 1,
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