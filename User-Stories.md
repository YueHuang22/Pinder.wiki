## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/sign-up` page:
    * I would like to be able to enter my email, name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.
      * So that I can easily log out to keep my information secure.

## Dog profile 

### Create dog profile 

* As a logged in user, I want to be able to create new dog profile.
  * When I'm on the `/dogs` page:
    * I can write and submit a new dog form.
      * So that I can share my dog profile with other users.

### Viewing dog profile

* As a logged in user, I want to be able to view other dogs' profile pages.
  * When I'm on the `/dogs` page:
    * I can view different dogs' profiles.
      * So that I can read and interact with different dogs.

* As a logged in user, I want to be able to view a specific dog profile.
  * When I'm on the `/dogs/:id` page:
    * I can view the detailed content of that dog.
      * So that I can decide whether to schedule a playdate with this dog.

### Updating dog profile

* As a logged in user, I want to be able to edit my dog's profile.
  * When I'm on the `/dogs/:id` page:
    * I can click "Edit" to make permanent changes to dog profile I have created.
      * So that I can fix any errors I make in my dog's profile.

### Deleting dog profile

* As a logged in user, I want to be able to delete my dog profile by clicking a "Delete" button associated with the profile.
  * When I'm on the `/dogs/:id` page:
    * I can click "Delete" to permanently delete a dog profile I have created.
      * So that I can easily remove it when I don't want to find playdates for my dog.


## Playdate 

### Create playdate

* As a logged in user, I want to be able to create a playdate.
  * When I'm on the `/dogs/:id` page:
    * I can write and submit a new playdate.
      * So that I can schedule a playdate for my dog.

### Viewing playdate

* As a logged in user, I want to be able to view my playdates.
  * When I'm on the `/dogs` page:
    * I can view all my playdates.

### Updating playdate

* As a logged in user, I want to be able to edit my playdates.
  * When I'm on the `/dogs` page:
    * I can click "Edit" to make permanent changes to playdate I have.
      * So that I can change the time of my dog's playdate.

### Deleting playdate

* As a logged in user, I want to be able to delete my playdates.
  * When I'm on the `/dogs` page:
    * I can click "Delete" to permanently delete the playdate I have.
      * So that I can easily remove it when I can't make it to the playdate.

## Posts

### Create post

* As a logged in user, I want to be able to create post.
  * When I'm on the `user/:id/posts` page:
    * I can write and submit a new post.
      * So that I can share a story about my dog's playdate.

### Viewing posts

* As a logged in user, I want to be able to view posts.
  * When I'm on the `user/:id/posts` page:
    * I can view different posts created by that user.
      * So that I can read and interact with the posts.

### Updating post

* As a logged in user, I want to be able to edit my posts.
  * When I'm on the `user/:id/posts/:id` page:
    * I can click "Edit" to make permanent changes to post I have created.
      * So that I can fix any errors I make in my post.

### Deleting post

* As a logged in user, I want to be able to delete my post.
  * When I'm on the `user/:id/posts/:id` page:
    * I can click "Delete" to permanently delete a post I have created.
      * So that I can easily remove it when I don't want to show that post.

## Comments

### Create comment

* As a logged in user, I want to be able to create comment for a post.
  * When I'm on the `/posts/:id` page:
    * I can write and submit a new comment.
      * So that I can interact with my new dog friends.

### Viewing comments

* As a logged in user, I want to be able to view comments on posts.
  * When I'm on the `/posts/:id` page:
    * I can view different comments.
      * So that I can read about the post and the comments.

### Updating comment

* As a logged in user, I want to be able to edit my comment.
  * When I'm on the `/posts/:id` page:
    * I can click "Edit" to make permanent changes to comment I have created.
      * So that I can fix any errors I make in my comment.

### Deleting comment

* As a logged in user, I want to be able to delete my comment by clicking a Delete button.
  * When I'm on the `/posts/:id` page:
    * I can click "Delete" to permanently delete a comment I have created.
      * So that I can easily remove it when I don't want my comment to display.

