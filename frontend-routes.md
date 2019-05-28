## Frontend Routes

+ `/`
  + `SessionForm`
+ `/discover`
  + `TrackIndex`
    + `TrackIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `TrackIndex`
    + `TrackIndexItem`
+ `/upload`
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