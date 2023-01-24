# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So I can save time without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the splash page.
      * So I can easily log out to keep my information secure.

## Posts

### Create Posts

* As a logged in user, I want to be able to post new posts.
  * When I'm on the homepage:
    * I can write and submit a new post.
      * So I can share my thoughts and memes with my friends.

### Viewing Posts

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Posts.
  * When I'm on the homepage:
    * I can view the most recently posted Posts.
      * So I can read and interact with the thoughts and memes of my friends.

* As a logged in _or_ logged out user, I want to be able to view a specific Post and its associated comments and likes.
  * When I'm on the `/posts/:id` page:
    * I can view the content of the post, as well as the associated comments and likes.
      * So I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

### Updating Posts

* As a logged in user, I want to be able to edit my Posts by clicking an Edit button associated with the Post anywhere that Post appears.
  * When I'm on the `/`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click an "Edit" button to make permanent changes to Posts I have posted.
      * So I can fix any errors I make in my post.

### Deleting Posts

* As a logged in user, I want to be able to delete my Posts by clicking a Delete button associated with the Post anywhere that Post appears.
  * When I'm on the `/`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Delete" to permanently delete a Post I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Comments

### Create Comments

* As a logged in user, I want to be able to comment new comments.
  * When I'm on the homepage I can interact with a post and leave a comment:
    * I can write and submit a new comments.
      * So I can share my thoughts and memes with my friends' posts.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view a selection of the comments associated with a Post.
  * When I'm on the homepage:
    * I can view the most recently posted Posts with recent comments.
      * So I can read and interact with the thoughts and memes of my friends.

* As a logged in _or_ logged out user, I want to be able to view a specific Post and its associated comments.
  * When I'm on the `/posts/:id` page:
    * I can view the comments of the post, as well as the associated comments and likes.
      * So I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

### Updating Comments

* As a logged in user, I want to be able to edit my Comments by clicking an Edit button associated with the Comment anywhere that Comment appears.
  * When I'm on the `/posts/:id` pages or when i'm viewing the comment I have made:
    * I can click an "Edit" button to make permanent changes to Comments I have posted.
      * So that I can fix any errors I make in my comment.

### Deleting Comments

* As a logged in user, I want to be able to delete my Comments by clicking a Delete button associated with the Comment anywhere that Comment appears.
  * When I'm viewing the comment I have made:
    * I can click "Delete" to permanently delete a Comment I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.



