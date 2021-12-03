# Users
### Sign Up Functionality
**User Story**
- [ ] As a User, I want to create an account (`/signup`) so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a sign-up form (`/signup`).
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] The user is redirected to a user's dashboard (`/${user}/dashboard`).
- [ ] The user can visually identify they’ve been logged in/signed up by having their username displayed in the navigation bar. 
***

### Login Functionality
**User Story**
- [ ] As a User, I want to log in (`/login`) with my previously created account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for login (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a login form (`/login`). 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] The user is redirected to the user's dashboard (`/${user}/dashboard`).
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 
***

### Logout Functionality
**User Story**
- [ ] As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in).
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in.
- [ ] The logged-out user can log in with a separate account without issue. 
- [ ] The logged-out user gets redirected to the (`/login`) page.
***

### Demo User Functionality
**User Story**
- [ ] As a User, I can use a Demo Account so that I can quickly see the features the app provides me without having to register.

**Acceptance Criteria**
- [ ] A link/button appears in the navigation bar titled “Demo Login”  (only when logged out).
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (previously created for showing off the app) without the need to fill out the signup/login form. 
- [ ] The user is redirected if they successfully completed the login form.
***
# Songs
### 1. Create Song Functionality
**User Story**
- [ ] As a Logged-in User, I can create or add a song.

**Acceptance Criteria**
- [ ] A link/button appears in the sidebar to create a song (`/${user}/dashboard/songs/${song_name OR id}`)
- [ ] When clicking this button/link the user gets redirected to a modal to enter meta-data for the song and also upload it.
- [ ] The song is created and stored without a page re-render on (`/${user}/dashboard/`) which points to (`/${user}/dashboard/${song_name OR id}`)
***

### 2. View Songs Functionality 
**User Story**
- [ ] As a Logged-in User, I can view all my current songs at (`/${user}/dashboard/songs/`).

**Acceptance Criteria**
- [ ] There is a pane in the sidebar that I can click to directly view all my songs.
- [ ] In the user dashboard (`/${user}/dashboard/`), there is also a component or row that displays all my songs.
***

### 3. Update Songs Functionality 
**User Story**
- [ ] As a Logged-in User, I can edit my songs at (`/${user}/dashboard/songs`).

**Acceptance Criteria**
- [ ] When viewing a broad list of my songs, I can select a specific song to edit its details.
- [ ] When in the view of a specific song (`/${user}/dashboard/songs/${song_name OR id}`), I can edit the meta-data of the song.
***

### 4. Delete Songs Functionality 
**User Story**
- [ ] As a Logged-in User, I can delete songs at (`/${user}/dashboard/songs`).
- [ ] As a Logged-in User and viewing a specific song, I can delete that song (`/${user}/dashboard/songs/${song_name OR id}`).

**Acceptance Criteria**
- [ ] As a Logged-in User and viewing the broad overview of all current songs from my dashboard, I can delete a song.
- [ ] When in the view of a specific song, I can delete the specific song.
***
# Playlists
### 1. Create Playlist Functionality 
**User Story**
- [ ] As a Logged-in User, I can create a playlist from (`/${user}/dashboard`).

**Acceptance Criteria**
- [ ] A link/button appears in the sidebar to create a playlist.
- [ ] When clicking this button/link the user gets prompted to name the new playlist.
- [ ] The playlist is dynamically created without a page re-render on (`/${user}/dashboard/`) which points to (`/${user}/dashboard/${playlist_name OR id}`)
***

### 2. View Playlists Functionality 
**User Story**
- [ ] As a Logged-in User, I can view all my current playlists at (`/${user}/dashboard`).

**Acceptance Criteria**
- [ ] There is a pane in the sidebar that displays a broad overview of all current playlists.
- [ ] When clicking on a specific playlist, the user dashboard will render the songs contained within that playlist.
***

### 3. Update Playlists Functionality 
**User Story**
- [ ] As a Logged-in User, I can edit playlists at (`/${user}/dashboard`).
- [ ] As a Logged-in User, I can browse songs and add them to a specific playlist (`/${user}/dashboard/${playlist_name OR id}`), thereby editing the associated playlist.

**Acceptance Criteria**
- [ ] When viewing the broad overview of all current playlists from my dashboard, I can re-order my playlists.
- [ ] When in the view of a specific playlist (`/${user}/dashboard/${playlist_name OR id}`), I can edit the name of the playlist.
***

### 4. Delete Playlists Functionality 
**User Story**
- [ ] As a Logged-in User, I can delete playlists at (`/${user}/dashboard`).
- [ ] As a Logged-in User and viewing a specific playlist, I can delete that playlist (`/${user}/dashboard/${playlist_name OR id}`).

**Acceptance Criteria**
- [ ] As a Logged-in User and viewing the broad overview of all current playlists from my dashboard, I can delete a playlist.
- [ ] When in the view of a specific playlist, I can delete the playlist.
***

# Followers/Following Functionality
### 1. Create a Follower/Following relationship
**User Story**
- [ ] As a Logged-in User, I can follow another user which .extends their genres liked to mine.

**Acceptance Criteria**
- [ ] When viewing a user's profile, there is a button I can click to follow them.
***

### 2. View Followers/Following Functionality 
**User Story**
- [ ] As a Logged-in User, I can view all the people I am following or those who follow me at (`/${user}/dashboard`).

**Acceptance Criteria**
- [ ] There is a pane in the dashboard that displays a broad overview of all the people I am following and those who who follow me.
***

### 3. Delete Followers/Following Functionality 
**User Story**
- [ ] As a Logged-in User, I can remove my relationship with who I follow and who my followers are at (`/${user}/dashboard`).
- [ ] When viewing a user's profile, there is a button I can click to no longer follow them.

**Acceptance Criteria**
- [ ] As a Logged-in User, when viewing all the people I am following or those who follow me at (`/${user}/dashboard`), there is a button I can click to remove this relationship.
- [ ] When in the view of a specific user's profile, there is a button I can click to no longer follow them.
***

# Search
### Search Functionality
**User Story**
- [ ] As a Logged-in User, I can search for meta-information regarding
* artists 
* songs (song titles and song albums)
* playlists (my own playlists)

**Acceptance Criteria**
- [ ] There is a search link on the left. Upon clicking it, a search bar is rendered at the top of the main page.
- [ ] Upon typing and completing a search term in the search bar, the to results in songs, artists, and playlists are displayed.

# Continuous play while navigating site
### Continuous Play Functionality
**User Story**
- [ ] As a Logged-in User, I can play a song and this persists as I browse through the different elements of the site.

**Acceptance Criteria**
- [ ] When clicking on songs, playlists, or profiles, the song does not stop playing.
***