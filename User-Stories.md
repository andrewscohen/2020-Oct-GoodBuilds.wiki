**\*** THIS NEEDS TO BE EDITED \*\*\*\*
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
  - Display the message `Invalid Login :( please try again.`
- What happens if the user enters the wrong password?
  - Display the message `Invalid Login :( please try again.`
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
   - **Then** I will be redirected to the `/login` route**\*** THIS NEEDS TO BE EDITED \*\*\*\*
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
  - Display the message `Invalid Login :( please try again.`
- What happens if the user enters the wrong password?
  - Display the message `Invalid Login :( please try again.`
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
via a signup form**, so that I can **access Goodbuild**.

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
4. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a user that just signed up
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
  - Display the message `Invalid Login :( please try again.`
- What happens if the user enters the wrong password?
  - Display the message `Invalid Login :( please try again.`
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

## User Profile Page

As a **logged-in user**, I want to **be able to see all the reviews that I
created**, so that I can **browse through all my thoughts I shared with the
other users on Goodbuild**.

As a **logged-in user**, I want to **be able to see all the reviews for a single
user other than myself**, so that I can **browse through all the thoughts for
the user that I'm interested in knowing more about at the moment**.

...Questions and Acceptance Criteria

## See all the Projects

As a **logged-in user**, I want to **see all the furniture types as a grid on the homepage**, so that I can **navigate more easily to the project I am interested in**.

### Projects Questions

- Who will be able to search projects?
  - Everyone regardless of authentication.
- What route will be use for Projects?
  - The route would be goodbuilds/types/projects to get to the project page.
- How will the projects look on the page?
  - The projects will be displayed in a grid with an image and a title/label.
- What will be displayed on a projects page?

  - Each projects page will display the project title, an image of the project, the producer, all user reviews, an average rating, links to the owner's manual if available, and a link to an instructional YouTube video if available.

\***\*\*\*\*\***Will use this later**\*\***\***\*\***

- Will the user be able to leave feedback?
  - A logged-in user will be able to leave a review and rating.
- Can a user save information on a project they are interested in?
  - A logged-in user can save a project to their individual workspace.
- What happens if someone searches for a piece of furniture that doesn't exist on the website?
  - The user will be redirected to an error message page that says the piece of furniture doesn't exist.

### Projects Acceptance Criteria

1. **Given** that I am a user on the site

   - **When** I want to find a project
   - **Then** I will use the furniture type page to navigate to the project I'm interested in

2. **Given** that I am a user on the site

   - **When** I want to find a project
   - **Then** I will use the furniture search feature

3. **Given** that I am a user on the site
   - **When** a projects page is opened
   - **Then** it will display the project title, an image of the project, the producer, all user reviews, an average rating, links to the owner's manual if available, and a link to an instructional YouTube video if available.

## Workshop

As a **logged-in user**, I want to **add a project to the workshop**, so that I can **bookmark, save, or edit the project**.

As a **logged-in user**, I want to **update the build status of a project**, so that I can **keep my workshop up to date with my current plans**.

### Workshop Questions

- How will the user add projects to their workshop?
  - The user will be able to add projects to their workshop by clicking a button that also sets their build status (want to build, will build, have built)
- What will be displayed on the workshop page?
  - The workshop page will display a projects container that displays an image and title of all the images they've added to their workshop. Will also display the users name and profile information. It will also display their reviews on a certain project.
- Can a user delete projects on their workshop page?
  - Yes they can remove projects by clicking the delete button.
- Can a user edit projects on their workshop page?
  - Yes they can edit the build status.
- Can a user edit the rating on their workshop page?
  - Yes they can update the rating on their workshop page.

### Workshop Acceptance Criteria

1. **Given** that I am a logged-in user on the site

   - **When** I want to see "My Workshop" page
   - **Then** I click on "My Workshop" button.

2. **Given** that I am an unauthenticated user on the site

   - **When** I want to save projects I'm interested in
   - **Then** I will sign-up as a user to be able to access the "My Workshop" feature

3. **Given** that I am a logged-in user on the site

   - **When** I want to see all projects that I have saved
   - **Then** I will look at "My Projects" containter on "My Workshop" page

4. **Given** that I am a logged-in user on the site

   - **When** I want to leave a review of the project I just completed
   - **Then** I can navigate to the project page to leave a review

5. **Given** that I am a logged-in user on the site

   - **When** I want to update a rating of the project I just completed
   - **Then** I can update the rating on "My Workshop" page

6. **Given** that I am a logged-in user on the site
   - **When** I physically am building the project
   - **Then** I can update the status of my build on the website

## Edit status of project

As a **logged-in user**, I want to **update the build status of a project**, so that I can **keep my workshop up to date with my current plans**.

### Build Status Questions

- Can all users change build status?
  - Only logged-in users are able to access the build status
- What is a build status?
  - The build status is defined in 3 status states (want to build, currently building, have built)
- How does a user update the build status?
  - There is a dropdown button on the "Projects" page as well as the "My Workshop" page.

### Build Status Acceptance Criteria

1. **Given** that I am unauthenticated user

   - **When** I want to update the build status of a project I'm working on
   - **Then** I will get an error message prompting me to sign up or log in.

2. **Given** that I am a logged-in user on the site

   - **When** I am in different phases of building the actual piece of furniture
   - **Then** I can change the status on the site.

3. **Given** that I am a logged-in user on the site
   - **When** I want to update my build status
   - **Then** I go to "My Workshop" page or "Projects" page and click on the dropdown button.

## Reviews

As a **logged-in user**, I want to **leave a review on a project**, so that I can **share my opinion on the project.**.

As a **unauthenticated user**, I want to **view the review of a project**, so that I can **ensure the quality of the projects I am interested in.**.

As a **unauthenticated user**, I want to **view the rating of a project**, so that I can **ensure the quality of the products I am interested in.**.

As a **logged-in user**, I want to **leave a rating on a project**, so that I can **give feedback to the community**.

### Review Questions

- Can any user leave a review?
  - Only logged-in users are able to leave a review.
- What happens if an unauthenticated user tries to leave a review?
  - The comment box is not available until a user is logged in. The comment box is replaced by a log in or sign up prompt that says "Log in or sign up to leave a comment."
- Can any user see a review?
  - Yes, all users have access to this functionality
- How does a logged-in user leave a review?
  - There will be a text area varchar(1000) for the user to type in and a submit button.
- Can a user edit a review?
  - Yes there will be an option to edit reviews the user has made.
- Can the user make more than one review per project?
  - No the user can only make one review per project.
- Can a user respond to a comment submitted by another user?
  - A user can reference another user in their own review, but there will not be an availble field to reply to other user's comment directly.
- How will a user know that the comment has been submitted?
  - An AJAX call will be made and a comment will be displayed on the project thread

### Review Acceptance Criteria

1. **Given** that I am an unauthenticated user on the site

   - **When** I want to leave a review on a project
   - **Then** I must sign up or log in

2. **Given** that I am a logged-in user on the site

   - **When** I want to leave a review on a project
   - **Then** I can fill in the text area on the project page and click submit when the comment has been written

3. **Given** that I am a logged-in user on the site
   - **When** I have typed a review on a project and clicked submit
   - **Then** the comment will appear in the project thread

## Project Page Bonus features

- Expected time of completion
- Project deadlines
- Project difficulty level

# Bonus

## Tags

As a **unauthenticated user**, I want to **be able to search by keyword**, so that I can **quickly identify projects I'm passionate about**.
