# Users
As a user who is not logged in and arrives on the landing page, I can log in, sign up or proceed as a demo user.

## Sign Up ("/signup")
* As an unregistered and unauthorized user, I can sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
     * I can enter my username, password, email, first name, and last name.
     * I must answer if I'm an artist or not:
        * If yes, I must fill out my artist name, country, and bio.
     * If sign-up is successful, redirect to `/home`.
  * If data is incomplete or invalid:
     * The validation errors should be displayed next to the input and the submit button should not be clickable.
     * The button should remain unclickable until the validation errors are handled.

## Log In ("/login")
* As an unregistered and unauthorized user, I can log in to the website via modal.
  * When the modal is open: 
    * I should be able to enter a valid email or username and password.
    * If I do not have either of these, I should see a sign-up button.
      * If login is successful, redirect to `/home`.
  * If data is incomplete or invalid:
     * The validation errors should be displayed next to the input and the login button should not be clickable.
     * The button should remain unclickable until the validation errors are handled.

## Log Out
* As a logged-in user, I can log out via any page by clicking on the profile button.
  * After I log out, I should be redirected to the `/`.

## Update User Profile
* As a logged-in user, I can change my profile account information after clicking a button that redirects me to a modal.
  * This includes my email address, username, password, profile image, first name, and last name.
    * If I am an artist, I can also change my artist name, biography, and country.
      * After submission, I am redirected to the present page with the information updated.

## Delete User Profile
* I can click a button that redirects me to a deletion modal.
  * The modal asks me if I want to delete my profile.
    * If yes, the page refreshes, and I am redirected to the landing page with my account gone
    * If no, I am redirected back to the present page with nothing changed. 

## Demo User ("/demo")
* If I click the Demo User button, I can test the site's features and functionality.  

***

# Landing Page ("/")
This is what I will see upon first entering the site, and it will change depending on whether I log in as a regular user or an artist creator.

## Home ("/home")
* As a logged-in user, I should see a navigation bar including a home button, search bar, "all songs" label, and profile button that has a dropdown menu to view my playlists, likes, comments, and a log-out button.
  * The navigation bar can also be seen on all pages.

* As a logged-in user, I should see a music player that can start, stop, and move to the next, or previous songs.
  * Within the music player, I can like a song.
    * When liking a song, a pop-up should appear confirming my selection.
  * The music player can also be seen on all pages.
  * If I am not signed into an account, I can only access the songs directory; I cannot play or add songs.

* As a logged-in user, I can see three recently played songs and an assortment of other random songs according to the genre most listened to by the user.

## Home (Artist ver) ("/home/{artist_name}")
* As a logged-in artist, I can see everything listed above, alongside a few other features.
  * I can view the latest five comments on my songs.
  * I can view which of my songs were most liked (top five).
  * I can view the number of plays on my top five songs.
  * I can view buttons that say "create a new song" and "delete a song."

* The navigation bar is also expanded.
  * As a logged-in artist, I can view all my created songs and a "create a new song" option.

***

# Songs
I can view several pages that will display the songs on the platform in various ways.

## All Songs ("/songs")
* After clicking on "all songs", I can view all of the songs on the platform (as a user or artist).
  * On this page, I can browse songs directly through a separate search bar.
  * I can order them either by date created, name, most liked, or length.

## Artist Songs ("/home/{artist_name}/songs")
* After clicking on "my songs", it displays all the songs the artist has created.
  * The "create a new song" button/link is also provided here.
  * There are also options to either update or delete a song.

## Song ("/songs/{song_id}")
* After clicking on a song (as a user or artist), I can view the song's details such as the title, how long the song is, the genre, the cover art, how many plays and likes it's received, and any comments on it.

## Create New Song ("/songs/new_song")
* After clicking on "create a new song" as a logged-in artist, I am sent to a new form.
  * The form asks for the title, genre, and cover art.
  * The form also has a submit button.
    * After submitting, it redirects to the artist's page, with the new song added.

## Update Song ("/songs/update_song")
* In the "Artist Songs" page, I can click a button that redirects me to a new form.
  * The form operates similarly to the "Create New Song" form; the original data is still there, and I can change it accordingly.
    * Upon submission, I am redirected to the artist's page, with the new song updated.

## Delete Song
* In the "Artist Songs" page, I can click a button that redirects me to a deletion modal.
  * The modal asks me whether or not I want to delete the song.
    * If yes, the page refreshes with the song in question no longer there.
    * If no, I am redirected back to the page with nothing changed. 

***

# Comments
As both a regular user and an artist creator, I can do the following with comments: view ones that were already created, and create, update, or delete my own.

* In general, I can view comments created on a song's page.
  * There is a button that allows me to create my own comment on the page.
  * If I have already left a comment, then I can also see buttons that allow me to either update or delete it.

## Viewing Comments ("/comments")
* After clicking on the "comments" option from the navigation bar, I am redirected to a page that shows all of the comments I have created.

## Creating a New Comment("/comments/new")
* I can click a button found on both the song's page and my comments page that redirects me to a new form.
  * The form asks me to leave a message regarding the song.
    * Upon submission, I am redirected to the song's page with the new comment included.

## Updating Comments ("/comments/edit")
* I can click a button found on both the song's page and my comments page that redirects me to a new form.
  * The form operates similarly to the "Creating New Comment" form; the original data is still there, and I can change it accordingly.
    * Upon submission, I am redirected to the song's page with the comment updated.

## Deleting Comment
* I can click a button found on both the song's page and my comments page that redirects me to a deletion modal.
  * The modal asks me whether or not I want to delete the comment.
    * If yes, the page refreshes with the comment in question no longer there.
    * If no, I am redirected back to the page with nothing changed. 

***

# Likes
As both a regular user and an artist creator, I can do the following with likes: view the number that a song has, leave one on a song, or remove it.

* From the landing page or a song's page, I can see how many likes it has.
  * Clicking on a symbol next to the number allows me to like that song.
    * Clicking the symbol again allows me to take away the previous like given.

***

