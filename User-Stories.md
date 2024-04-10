# Summary
* A user story is an informal, general explanation of a software feature written from the perspective of the end user. Its purpose is to articulate how a software feature will provide significance to the customer.

# Users
* As a user who is not logged in and arrives on the landing page, I can log in, sign-up or proceed as demo user.

## Sign Up
* As an unregistered and unauthorized user, I can sign up for the website via sign-up form.
  * When I'm on the `/signup` page:
     * I can enter my username, password, email, first name, and last name.
     * I must answer if I'm an artist or not:
        * If yes, I must fill out my artist name, country, and bio.
     * If sign-up is successful, redirect to `/home`.
  * If data is incomplete or invalid:
     * The validation errors should be displayed next to the input and the submit button should not be clickable.
     * The button should remain unclickable until the validation errors are handled.

## Log In
* As an unregistered and unauthorized user, I can log in to the website via modal.
  * When the modal is open: 
    * I should be able to enter a valid email or username and password.
    * If I do not have either of these, I should see a sign-up button.
      * If login is successful, redirect to `/home`.
  * If data is incomplete or invalid:
     * The validation errors should be displayed next to the input and the login button should not be clickable.
     * The button should remain unclickable until the validation errors are handled.

## Log Out
* As a logged in user, I have the ability to log out via any page by clicking on the profile button.
  * After logging out, I should be redirected to the `/`.

## Demo User
* Once the Demo User button is clicked, I have the ability to test the site's features and functionality.  

## Home 
* As a logged in user, I should see a navigation bar that has a home button, search bar, and profile button that has a dropdown menu to view my playlists, likes, and log out option.
  * The navigation bar can also be seen on all pages.

* As a logged in user, I should see a music player that can start, stop, and move to the next, or previous songs.
  * Within the music player, I have the ability to like a song.
    * When liking a song, a pop-up should appear confirming my selection.
  * The music player can also be seen on all pages.

* As a logged in user, I can see what was recently played, and then all songs currently on the database.

## Home (Creator ver)
* As a logged in creator, I can see everything listed above, alongside a few other features.
  * I can view the latest five comments on my songs.
  * I can view which of my songs were most-liked (top five).
  * I can view the number of plays on my top five songs.

## 