# Initiatives
Registration and Login: This initiative aims to get to a goal where users will be presented with a friendly and secure registration/login system to access technology-related content.
## Epic 1: Registration
### User Story 1
    As a new user, Madison needs a registration form that contains fields for real name, email and password in order to successfully create her account.
#### Useful Feature
    A form that that validates the data entered.
#### Acceptance Criteria
    Email validation (e.g. username@gmail.com)
    Password validation: Minimum of 10 characters, 1 uppercase letter, 1 lowercase letter, 1 number and 1 special character.
    Form can't be submitted without filling everything out.
### User Story 2
    As a new user, Hannah wants to make sure that she receives email confirmation so that she can verify her account was created properly before accessing content.
#### Useful Feature
    Email service that will facilitate sending confirmation emails with a link that expires within 24 to 48 hours.
#### Acceptance Criteria
    Confirmation email sent within 3 to 5 minutes of account registration.
    Link contained in the email expires within 24 to 48 hours.
    Account isn't activated until confirmed through the email.
### User Story 3
    As a regular user, Katelyn wants helpful error messages to pop up if she were to fill out the form incorrectly.
#### Useful Feature
    Form will constantly check the data entered in real-time and provide a meaningful error message according to any anomalies encountered.
#### Acceptance Criteria
    Data validation for all data fields with appropriate error messages (e.g. "Password doesn't meet one or more minimum requirements.")
    Error messages disappear upon correcting the data on the form.
    Submission isn't possible until any and all errors are resolved.
## Epic 2: Login
### User Story 1
    As a returning user, Isabella needs to be presented with a friendly login screen where she can enter her credentials.
#### Useful Feature
    Meaningful interface that presents a login screen with fields for her email and password.
#### Acceptance Criteria
    Both the email and password fields must be filled in for submission to be possible.
    Protect the data gathered from the login screen using secure encryption algorithms.
    Redirect the user to their unique dashboard within 5 seconds of a successful login attempt.
### User Story 2
    As a normal user, Rachel wants to be notified in the event that she enters the incorrect credentials so that she can correct the errors.
#### Useful Feature
    Meaningful error messages that will be presented upon unsuccessful login attempts.
#### Acceptance Criteria
    Either an incorrect email (e.g. wrong format) or an incorrect password will trigger a clear error message (e.g. "The credentials you provided are incorrect. Please try again.")
    Count the number of incorrect attempts made already in the background and lock the account after a certain number of attempts (e.g. Account is locked for 15 minutes after 5 failed attempts.)
### User Story 3
    As a normal user, Michelle wants to be presented with a "Forgot Password" option so that she can easily recover access to her account in the event that she forgets her login credentials.
#### Useful Feature
    Friendly and intuitive password reset process that will verify the user's identity and reset the credentials.
#### Acceptance Criteria
    An password reset email is sent within 3 to 5 minutes of verifying your identity.
    The link attached to the email expires within 24 to 48 hours.
    New password must adhere to the password requirements that were presented upon initial registration.