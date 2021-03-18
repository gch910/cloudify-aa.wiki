## Login
​
As an **unauthorized user**(before I login), I want to **be able to login to the website via
a form**, so that I can **access my private information**.
​
### Questions (New account creation, login, and guest/demo login)
  ​
- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message ```Invalid Login :( please try again.``` - ```Don't have an account?``` link to sign up
- What happens if the user enters the wrong password?
  - Display the message ```Invalid Login :( please try again.```
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  - not sure yet
​
### Acceptance Criteria (New account creation, login, and guest/demo login)
​
1. **Given** that I'm a logged-out user and
- **When** I'm on the `/login` route
   - **Then** there will be a login form with an email and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I will be redirected to the `/login` route
​
## Signup
​
As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access tbd**.
​
### Questions (signup)
​   
- Will the user enter a username and an email address to signup?
  - The user will use email and username to signup.
- Will we confirm their password during signup?
  - Yes
- What routes should we use for signup?
  - /signup
- Where should the user be redirected after signup?
  - /
- Will we allow OAuth authentication via a third party?
  - maybe?
- What happens if the user with the username or email already exists?
  - Error message of "username or email already exits"
- What happens if the user enters the wrong password confirmation?
  - User will be asked to re-enter password
​
### Acceptance Criteria (signup)
​
1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/signup` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters
   and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `Password must be at least 6 characters long.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
4. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
​
## Demo User
​
As a **first-time user who just wants to demo tbd**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access tbd without having to go through
the trouble of creating a new account**.at
​
### Questions (demo user)
- Will the demo user be able to search restaurants?
  - The demo user will be able to filter results.
- Will the demo user be allowed to save restaurants to personal lists?
  - The demo user will not have access to personal lists.
- Will the user be allowed view ratings and reviews for restaurant?
​
## Logout
​
As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.
​
### Questions (logout)
- What will the logout route be?
  - `/logout` redirected to `/`
- Where will the logout button be located?
  - In the navigation bar.
- Will the user be logged out due to inactivity?
  - No
- Will logging out securely delete all authentication for the session?
  - Yes

### Acceptance Criteria (logout)
1. **Given** that I am a **logged-in user**
   - **When** I select the logout button (located within the profile menu option)
   - **Then** I will be redirected to the homepage

## Song CRUD

As a **logged-in user**, I want to create, update, view, and delete songs I have posted via a button on the song. So that I can control what songs are associated with my account.
​
### Questions (Song CRUD)
- How will I be able to upload a song?
  - Via a upload form that will accept song details and an mp3 upload.
- How will I be able to update/delete my song?
  - There will be an update button on the song in your user profile
- How will I be able to view my songs?
  - In the user profile there will be a list of songs posted by that user.

### Acceptance Criteria (Song CRUD)
1. **Given** that I am a **logged-in user**
   - **When** I click the upload song button on the navbar or profile page
   - **Then**  I am able to upload an mp3 and fill out a song form to create a new song
2. **Given** that I am a **logged-in user**
   - **When** I navigate to my user profile
   - **Then**  I am able to update/delete my posted songs
3. **Given** that I am a **user**
   - **When** I navigate to another user profile
   - **Then**  I am able to view their songs

## Song progress bar
As a **user**, I want to listen to songs.
​
### Questions (Song progress bar)
- How will I be able to listen to a song?
  - Via the playback button and progress bar that loads when you click on a song.
- How will I be able to navigate through a song?
  - Via dragging the progress bar that populates with the current song you are listening to.
- How will I be able to pause, play, skip, replay
  - There are controls that are at the bottom of the window which allow you to use these features with their respective buttons.

### Acceptance Criteria (Song progress bar)
1. **Given** that I am a **user**
   - **When** I click on a song
   - **Then**  The song begins to play and the song bar controls become active for that song
2. **Given** that I am playing a song
   - **When** I drag the progress bar forward or backwards
   - **Then**  It will navigate through the song
3. **Given** that I am a playing a song
   - **When** I hit pause, play, forward skip or replay
   - **Then**  The song will make the appropriate action

## Comments
As a **logged in user**, I want to post comments.
​
### Questions (Comments)
- How will I be able to post a comment?
  - Via the comment submission form underneath the song.
- How will I be able to view my comments?
  - It will show up as a recent comment in the comment section of the song. And it will show up in the comment section of your profile.
- How will I be able to delete my comments?
  - You will have the option to delete comments from the song page. Or from your comment section in your profile.
- How will I be able to edit my comments
  - You will have the option to edit comments from the song page.  Can also edit from comment section on your profile.

### Acceptance Criteria (Comments)
1. **Given** that I am a **logged-in user**
   - **When** I submit a comment
   - **Then**  The the comment appears as a recent comment underneath the song
2. **Given** that I am a **logged-in user**
   - **When** I submit a comment
   - **Then**  I can view the comment from underneath the song. Or from viewing all my comments on my user page
3. **Given** that I want to delete a song
   - **When** I click to delete my comment on the song page or my user profile
   - **Then**  It removes the comment from my profile and the song page
4. **Given** that I want to edit a song
   - **When** I click to edit my comment on the song page or my user profile
   - **Then**  A form is displayed to edit the comment which updates it on the song page and my profile once submitted.

## Search Bar
As a **user**, I want to be able to search for songs by song, artist.
​
### Questions (Search Bar)
- How will I be able to search for a song by song or artist?
  - By typing into the search bar at the top of the page
- what results will my search yield?
  - Any songs/users that match the search will appear in the results list.
- What happens if I search for a song that doesn't exist?
  - I will be redirected to a page that says "Your search did not match any results"

### Acceptance Criteria (Search Bar)
1. **Given** that I am a **user**
   - **When** I type a song name or artist name in the search bar
   - **Then**  The page will redirect to a search results page
2. **Given** that I am a **user**
   - **When** I am redirected to the results page after entering my search
   - **Then** The results will include any matches
3. **Given** that I am a **user**
   - **When** I type a song name or artist name in the search bar that does not match any results
   - **Then**  The page will redirect to a "not found" page


## Likes
As a **logged-in user**, I want to be able to like songs.
​
### Questions (Likes)
- How will I be able to like a song?
  - There will be a heart icon on the song that you are able to click to like a song
- How will I keep track of my liked songs?
  - Your liked songs will appear with a filled in heart on the song and have a list of them on your user page

### Acceptance Criteria (Likes)
1. **Given** that I like a song
   - **When** I click the like icon on a song page
   - **Then**  It will fill the like icon with color and add the song to your liked list
2. **Given** that I unlike a song
   - **When** I click the like button on a song after I have already liked it
   - **Then** The song will become unliked and removed from your liked songs list

## User Pages
As a **logged-in user**, I want to be able to have a user page.
As a **user**, I want to be able to view other users pages.
​
### Questions (User Pages)
- How will I be able create a user page?
  - When you select create an account and register yourself, a user page will be created for you
- How will I be able to view other users pages
  - When you click on a username of another user it will take you to their user page

### Acceptance Criteria (User Pages)
1. **Given** that I want to have a user page
   - **When** I create an account/login to my account
   - **Then**  I will be able to view my user page
2. **Given** that I want to view other users pages
   - **When** I click on another users name
   - **Then** It takes me to their profile to view


​



​

