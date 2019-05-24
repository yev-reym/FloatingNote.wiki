## Frontend Routes

+ `/`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/tracks`  - for tracks on the root page
  + `TrackIndex`
    + `TrackIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `TrackIndex`
    + `TrackIndexItem`
+ `/tracks/new`
  + `TrackForm`
+ `/tracks/:trackId`
  + `TrackShow`
   + `CommentIndex`
     + `CommentIndexItem`
   + `/comments/new`
     + `CommentForm`
+ `/tracks/:trackId/edit`
  + `TrackForm`
+ `/comments/:commentId/edit`
  + `CommentForm`