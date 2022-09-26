# User Stories

## Users

### Sign up

* As a new and unauthorized user, I want to be able to sign-up for the website via a sign-up form.
  * When signing up:
    * I would like to enter my first name, last name, username, email, and password
    * I would like to be logged in after sign up so I can go straight to the site
  * When I enter bad data on sign-up form:
    * I would like to be told what validations I failed, and redo that part of the form

### Log in

* As a registered and unauthorized user, I would like to be able to log in for the website via log-in form.
  * When logging in:
    * Want to be able to enter my email/username and password on a form
    * Would like the website to log me in on successful submission of the form 
  * When entered with invalid information on the form:
    * I would like to be told what my issue was with the form via validations

### Demo User

* As an unregistered and unauthorized user I would like to be able to log in from login form via a demo user button
  * I would like to be able to go through the site as a regular user via the demo user button 
  
### Log out 

* As a logged in user I would like to be able to log out via a log out button on my nav bar at any point 
  * When logging out I would like to be redirected back to main page

## Videos

### Creating videos

* As a logged in user, I want to be able to post a new Video
  * When I'm on **/new-video** page: 
    * I can add and submit a new video to share to everyone using the site 

### Reading videos

* As a logged in or logged out user, I want to be able to view all available videos ordered by most recent => oldest
  * When I'm on /videos page:
    * I can view all videos posted by FlickTube

* As a logged in or logged out user, I want to be able to see a specific video and its associated comments 
  * When I'm on the `/videos/:id` page:
    * I can view the specific video as well as all its comments (likes?)
    * I can interact with the video with my own comments or likes

### Updating videos

* As a logged in (owner of video) user, I want to be able to edit a specific video by clicking an Edit button associated with the video
  * When I'm on /myVideos or /videos/:id:
    * I want to be able to edit the contents of the video/description so that I can change the video or description if there are any issues

### Deleting videos

* As a logged in (owner of video) user, I want to be able to delete a video as well as all its contents by clicking a delete button inside of the edit form 
  * When I'm on /myVideos or /videos/:id:
    * I want to be able to be shown a confirmation page before permanently deleting my video so if I realize I didn't want that video I can 
      easily delete it

## Comments

### Creating a Comment

* As a logged in user, I want to be able to add a comment to a video through a add a comment form displayed with the video component
  * When I am on the /videos/:id page:
    * I want to be able to write a comment on a video so that I can voice my opinion about the video

### Reading comments

* As a logged in or logged out user, I want to be able to view comments on a video 
  * When I am on the /videos/:id page:
    * I want to be able to see all the comments on a video under the video itself 

### Updating comments

* As a logged in (owner of comment) user, I want to be able to edit my comment on a video via an edit button associated to the comment
  * When I am on the /videos/:id page:
    * I want to be able to edit my comment with the info in my comment pre-populated in the form
      so that I can take out any mistakes or take back something from my comment

### Deleting a comment

* As a logged in (owner of comment) user, I want to be able to delete my comment on a video via a delete button
  * When I am on the /videos/:id page:
    * I want to be able to click a delete button and be given a confirmation for the delete, and finally delete the comment so that I can 
      make sure I really wanted to permanently delete my comment




 
