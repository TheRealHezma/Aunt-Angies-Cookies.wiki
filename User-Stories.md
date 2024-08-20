
# Signup
### **As an unauthorized user, I want to be able to signup to use the app via a modal that allows me to create a username and password to login**
### _Questions_
* How will an unregistered and unauthorized user be able to become an authorized user?
    * An unregistered and unauthorized user will be able to sign up for the website via a sign-up form modal.
* What information will the user provide to sign up?
     * The user will provide an email address, first name, last name, and preferred password on a clearly laid-out form.
* What happens if the user provides invalid data?
     * If the user provides invalid data, the form will display error messages for each invalid field and the submit button will be inactive. This allows the user to easily correct the errors and continue the signup process.
# Login
### **As an unauthenticated user, I want to be able to login to the website via a form, so that I can access my account and boards.**
### _Questions_
* Will the user enter a username or an email to login?
    * Users will log in using an email or username and password combination.
* What routes should an unauthorized user use for login?
    * Unauthorized users will use the /login route to access the login page.
* Where should the user be redirected after login?
    * Upon successful login, users will be redirected to the /homepage.
* What happens if the user doesn't exist yet?
    * Display the message Invalid Login please try again or signup if you haven't registered.
* What happens if the User enters the wrong password?
    * If a user enters an incorrect password, the system will indicate that the validation failed and repopulate the form with the previously entered valid entries.
* Should this story include allowing a user to reset their password?
    * Not yet -- maybe in a future story.
### _Acceptance Criteria_
1. If I am a user not signed up
    * I will only have visibility of the homepage
    * I will see a prompt to signup or login and a button with a demo account
2. If I am a user who is signed up
     * I will be able to login from the homepage
# Demo User
### **As a first-time user who just wants to try out Aunt-Angies-Cookies, I want to be able to login as a demo user with a single button click on the login and signup form, so that I can explore the site features without having to signup.**