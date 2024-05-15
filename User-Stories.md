## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.


## Expenses

### Create Expense

* As a logged in user, I want to be able to create a new expense.
  * When I'm on the `/:userId` page:
    * I can add a new expense between a friend or a group.
      * So that I can split expenses between my friend or group.

### Viewing Expenses

* As a logged in user, I want to be able to view all of my pending and settled expenses.
  * When I'm on the `/:userId/all` page:
    * I can view the ten most recently pending or settled expenses.
      * So that I can view my current and past expense history.

* As a logged in user, I want to be able to view all of my pending expenses.
  * When I'm on the `/:userId/dashboard` page:
    * I can view the ten most recent unsettled expenses whether I owe someone or they owe me.
      * So that I can view all my current unsettled expenses.

* As a logged in user, I want to be able to view a specific expense and its associated friends, group, comments, notes, and amounts due.
  * When I'm on the `/:userId/all` page:
    * I can view the details of the expense, as well as the associated friends, group, comments, notes, and amounts due.
      * So that I can see what I owe, what is owed to me, and add comments to and edit the specified expenses (when expense is expanded).

* As a logged in user, I want to be able to view a specific expense and its associated friends, group, comments, notes, and amounts due.
  * When I'm on the `/:userId/dashboard` page:
    * I can view the details of the expense, as well as the associated friends, group, comments, notes, and amounts due.
      * So that I can see what I owe, what is owed to me, and have the ability to add comments to and edit the specified expenses (when expense is expanded).

### Updating FauxTweets

* As a logged in user, I want to be able to edit my FauxTweets by clicking an Edit button associated with the FauxTweet anywhere that FauxTweet appears.
  * When I'm on the `/fauxtweets`, `/fauxtweets/:id`, or `/users/:id/fauxtweets` pages:
    * I can click "Edit" to make permanent changes to FauxTweets I have posted.
      * So that I can fix any errors I make in my FauxTweets.

### Deleting FauxTweets

* As a logged in user, I want to be able to delete my FauxTweets by clicking a Delete button associated with the FauxTweet anywhere that FauxTweet appears.
  * When I'm on the `/fauxtweets`, `/fauxtweets/:id`, or `/users/:id/fauxtweets` pages:
    * I can click "Delete" to permanently delete a FauxTweet I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
