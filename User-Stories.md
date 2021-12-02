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
- [ ] As a Logged-in User, I can browse songs and add them to a specific playlist, thereby editing the associated playlist.

**Acceptance Criteria**
- [ ] When viewing the broad overview of all current playlists from my dashboard, I can re-order my playlists.
- [ ] When in the view of a specific playlist, I can edit the name of the playlist.
- [ ] When in the view of a specific playlist, I can click an "Add Song to Playlist" button that will allow me to add a song to the playlist.
***

### 4. Delete Playlists Functionality 
**User Story**
- [ ] As a Logged-in User, I can delete playlists at (`/${user}/dashboard`).
- [ ] As a Logged-in User and viewing a specific playlist, I can delete that playlist.

**Acceptance Criteria**
- [ ] As a Logged-in User and viewing the broad overview of all current playlists from my dashboard, I delete a playlist.
- [ ] When in the view of a specific playlist, I can edit the name of the playlist.
***

### Leave Group Functionality 

**User Story**

As a Logged-in User that is a part of a group that I do not own (`/${user}/dashboard/#groupId`), I can leave that group.

**Acceptance Criteria**
- [ ] A button appears in group settings to leave the group.
- [ ] When clicking this button the user gets prompted if they are sure.
- [ ] If confirmed by the user, the user leaves the group and it is removed from the user's dashboard.
- [ ] If successful, user is redirected to their homepage (`/${user}/dashboard`).


# Self-Dashboard Tasks
### Add Task To One's Own Dashboard

**User Story**

As a Logged-in User situated at my dashboard (`/${user}/dashboard`) I can create a new task for myself.

**Acceptance Criteria**
- [ ] A button appears that allows the user to create a new task.
- [ ] When clicked, the user is prompted for the task name and due date.
- [ ] If successful, the task appears in the user's dashboard without having to refresh the page.


### Remove Task From One's Own Dashboard

**User Story**

As a Logged-in User situated at my dashboard (`/${user}/dashboard`) I can set a task to 'complete'.

**Acceptance Criteria**
- [ ] A button appears next to every task on the uncompleted list that allows the user to mark the task as complete.
- [ ] When clicked, the task is moved from uncompleted list to completed list.
- [ ] Completed is ordered according to task completion.


# Group Dashboard Tasks
### Add Task To A Group  

**User Story**

As a Logged-in User and owner of a group (`/${user}/dashboard/#groupId`), I can create a new task.

**Acceptance Criteria**
- [ ] A button appears that allows the user/owner to create a new task.
- [ ] When clicked, the user is prompted for the task name, due date, and fellow team member to be assigned, defaulting to self.
- [ ] If successful, the task appears in the group's dashboard without having to refresh the page.

# Sub-Tasks
### Add A Sub-task to a Task  

**User Story**

As a Logged-in User and owner of a group (`/${user}/dashboard/#groupId/#taskId`), I can create a new sub-task.

**Acceptance Criteria**
- [ ] A button appears that allows the owner to create a new sub-task.
- [ ] When clicked, the user is prompted for the sub-task name.
- [ ] If successful, the sub-task appears in the group's dashboard, underneath the task to which it belongs, by clicking a drop-down widget.

### Completing a Sub-Task  

**User Story**

As a Logged-in User and owner of a group (`/${user}/dashboard/#groupId/#taskId`), I can mark a sub-task as complete.

**Acceptance Criteria**
- [ ] A check-box appears next to each sub-task that allows the group owner to mark the sub-task as complete.
- [ ] When clicked, the sub-task text is crossed out.



### Remove a Task From a Group  

**User Story**

As a Logged-in User and owner of a group (`/${user}/dashboard/#groupId`), I can remove a task.

**Acceptance Criteria**
- [ ] A button appears next to every task on the uncompleted list that. allows the group owner/assigned user to mark the task as complete.
- [ ] When clicked, the task is moved from uncompleted list to completed list.
- [ ] Completed is ordered according to the order of task completion.