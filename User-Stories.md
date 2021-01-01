***** THIS NEEDS TO BE EDITED **** 
Will document our "User Stories" here--gotta hear how others build those furniture designs!

## Login

As an **unauthorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**.

### Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message ```Invalid Login :( please try again.```
- What happens if the user enters the wrong password?
  - Display the message ```Invalid Login :( please try again.```
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  - We will use token-based auth for now

### Acceptance Criteria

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
   - **Then** I will be redirected to the `/login` route***** THIS NEEDS TO BE EDITED **** 
Will document our "User Stories" here--gotta hear how others build those furniture designs!

## Login

As an **unauthorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**.

### Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message ```Invalid Login :( please try again.```
- What happens if the user enters the wrong password?
  - Display the message ```Invalid Login :( please try again.```
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  - We will use token-based auth for now

### Acceptance Criteria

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

## Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access Bluebird**.

### Questions

- Will the user enter a username and an email address to signup?
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

### Acceptance Criteria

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

## Demo User

As a **first-time user who just wants to demo GoodBuilds**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access GoodBuilds without having to go through
the trouble of creating a new account**.

### Questions
- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message ```Invalid Login :( please try again.```
- What happens if the user enters the wrong password?
  - Display the message ```Invalid Login :( please try again.```
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  - We will use token-based auth for now

**Given** that I'm a logged-out user and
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


## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

### Questions
- Will the user see a status that confirms a succesful logout?
  - The user will be shown a div with a logout successful message.
- Where should the user be redirected after logging out?
  - The user will be redirected to the login page. 
- If the user closes the browser then will the session persist?
  - The session will be managed by our token authentication timeout but not by the browser
- What route will the logout use?
  - The '/logout' route

### Acceptance Criteria
1. **Given** that I am a logged-in user
   - **When** I click the logout button
   - **Then** the server will activate the '/logout' route and I will be redirected to the login page as an unauthorized user
2. **Given** that I am logged-out user
   - **When** I successfuly logged out
   - **Then** I will no longer have privileges granted to authorized users


**Given** 
   - **When** 
   - **Then** 

## See all the Projects

As a **logged-in user**, I want to **see all the furniture types as a grid on the homepage**, so that I can **navigate more easily to the project I am interested in**.

### Questions
- 
### Acceptance Criteria
## Create a Chirp

As a **logged-in user**, I want to **create a chirp via a form at the top of the
homepage**, so that I can **tell others my current thoughts**.

...Questions and Acceptance Criteria

## Edit a 

As a **logged-in user**, I want to **be able to edit my own chirp that I created
and show others that I edited it**, so that I can **better convey my thoughts
and let others know that my thoughts may have changed**.

As a **logged-in user**, I want to **see if chirps that other users made have
been edited**, so that I can **see if there was a difference in their original
chirp**.

...Questions and Acceptance Criteria

## Delete a Chirp

As a **logged-in user**, I want to **be able to delete my own chirp**, so that I
can **retract my thoughts from the rest of the users so none of the users in
Bluebird can see it anymore, including myself**.

...Questions and Acceptance Criteria

## Like a Chirp

As a **logged-in user**, I want to **be able to like a chirp**, so that I
can **convey my appreciation for a chirp to all other users**.

...Questions and Acceptance Criteria

## Unlike a Chirp

As a **logged-in user**, I want to **be able to unlike a chirp**, so that I
can **retract my appreciation for a chirp to all the other users**.

...Questions and Acceptance Criteria

## See number of likes for a Chirp

As a **logged-in user**, I want to **be able to see the number of likes for a
single chirp**, so that I can **see how many other users liked this chirp**.

...Questions and Acceptance Criteria

## User Profile Page

As a **logged-in user**, I want to **be able to see all the chirps that I
created**, so that I can **browse through all my thoughts I shared with the
other users on Bluebird**.

As a **logged-in user**, I want to **be able to see all the chirps for a single
user other than myself**, so that I can **browse through all the thoughts for
the user that I'm interested in knowing more about at the moment**.

...Questions and Acceptance Criteria



## See all the Projects

As a **logged-in user**, I want to **see all the furniture types as a grid on the homepage**, so that I can **navigate more easily to the project I am interested in**.

## Add project to the workshop

As a **logged-in user**, I want to **add a project to the workshop**, so that I can **bookmark, save, or edit the project**.

## Edit status of project

As a **logged-in user**, I want to **update the build status of a project**, so that I can **keep my workshop up to date with my current plans**.

## Leave a review on the project

As a **logged-in user**, I want to **leave a review on a project**, so that I can **share my opinion on the project.**.

## View project reviews

As a **unauthenticated user**, I want to **view the review of a project**, so that I can **ensure the quality of the projects I am interested in.**.

## View project ratings 

As a **unauthenticated user**, I want to **view the rating of a project**, so that I can **ensure the quality of the products I am interested in.**.

## Leave project rating

As a **logged-in user**, I want to **leave a rating on a project**, so that I can **give feedback to the community**.

## Project Page Bonus features
- Expected time of completion
- Project deadlines
- Project difficulty level

# Workshops

## Add projects to workshop

As a **logged-in user**, I want to **add a project to the workshop**, so that I can **bookmark, save, or edit the project**.

## Edit status of workshop

As a **logged-in user**, I want to **update the build status of a project**, so that I can **keep my workshop up to date with my current plans**.

## View personal reviews 

As a **logged-in user**, I want to ****, so that I can ****.