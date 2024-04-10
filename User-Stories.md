# Summary
* A user story is an informal, general explanation of a software feature written from the perspective of the end user. Its purpose is to articulate how a software feature will provide significance to the customer.

# Users
* As a user who is not logged in and arrives on the landing page, I can log in or sign-up and view the hero image.


## Sign Up
* As an unregistered and unauthorized user, I can sign up for the website via sign-up form.
  * When I'm on the `/signup` page:
     * I can enter my username, password, email, first name, and last name.
     * I must answer if I'm an artist or not:
        * If yes, I must fill out my artist name, country and bio.
     * If sign-up is successful, redirect to `/home`.
  * If data is incomplete or invalid:
     * The validation errors should be displayed next to the input and the submit button should not be clickable.
     * The button should remain unclickable until the validation errors are handled.

## Log in
* As an unregistered and unauthorized user, I can log in to the website via modal.
  * When the modal is open: 
    * I should be able to enter a valid email or username and password.
    * If I do not have either of these, I should see a sign-up button.
      * If login is successful, redirect to `/home`.
  * If data is incomplete or invalid:
     * The validation errors should be displayed next to the input and the login button should not be clickable.
     * The button should remain unclickable until the validation errors are handled.