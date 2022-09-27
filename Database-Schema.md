
![Screen Shot 2022-09-26 at 3 24 47 PM](https://user-images.githubusercontent.com/104233383/192391416-6d3ca5c2-dfaf-459c-8e6a-f145281aed97.png)


# Backend Routes

## Users

GET /api/users/:id
  * Returns information for one user

GET /api/session
  * Returns info for the logged in user

POST /api/session/login
  * logs in a user

POST /api/session/signup
  * signs up a user 

DELETE /api/auth/
  * log out a user

## Videos

GET /api/videos/
  * Returns all videos 

GET /api/videos/current
  * Returns all videos of current user

POST /api/videos
  * Creates a new video 

GET /api/videos/:videoId
  * Gets all information of a video

DELETE /api/videos/:videoId
  * Deletes a video

## Comments

GET /api/videos/:videoId/comments
  * Gets all comments of a video

POST /api/videos/:videoId/comments
  * Create a comment for a video

PUT /api/comments/:commentId
  * update and return an exiting review

DELETE /api/comments/:commentId
  * Delete a review 

## Likes

GET /api/videos/:videoId/likes
  * Get all likes of a video

POST /api/videos/:videoId/likes
  * Add a like or dislike to a video

PUT /api/likes/:likeId?
  * update status of a like or dislike (can be used for delete and edit?)





