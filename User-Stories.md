# User Stories

## Users

### Sign Up
* A non registered/authorized user is looking to register via the use of a signup form
  * When on the `/signup` page or signup modal
    * Any user should be able to enter an email, username, and password on an organized interface
    * The website must log the user in proper when successfully signing up
  * If invalid data is entered
    * The website must list the failed validations and communicate to the user to repopulate the form with correct entries
    * This makes it so reattempting to sign up is easy

### Log In
* A registered but unauthorized user is looking to log in with the use of a login form
  * When on the `/login` page or modal
    * The user should be able to enter their email and password onto an organized form
    * The website must log the user in upon successful form completion and access the website's functionality
  * If invalid data is entered
    * The website will inform of which validations have failed in the same fashion as signing up
    * The user should be allowed to refill and attempt to complete the form once more afterwards

### Demo User
* For unregistered/unauthorized users, a button allowing access to the site's functionality should also be an option
  * When on the `/login` page
    * Clicking on a 'Demo User' button should log a user in as a guest user with the same authorizations as a normal user
      * Allows for site testing without constantly needing to enter credentials

### Log Out
* Logged in users should be able to quickly and safely log out with an option in the navigation bar regardless of which page they may be on
  * While on any page
    * Logging out should redirect to the home page to keep info secure

## Items

### Create Items
* Logged in users should be allowed to create item listings
  * When on the `/items/new`
    * A new item can be written and posted for viewing
      * Allowing other users to see and rate the item

### Viewing Items
* Any user should be allowed to view the latest item listings
  * When on the home page or `/items` page
    * Users should be able to view all items, with the most recent listings taking priority
* Any user should be able to look at a specific listing on a separate page as well
  * When on the `/items/:id` page
    * Users can view the contents of an item as well as their ratings and reviews

### Editing Items
* Any user should be able to edit the contents of an item within a separate form
  * when on a `/items/:id` or `/items/current` page
    * Users should have the option to edit the item if they own the listing to fix any possible errors or make changes to the details

### Deleting Items
* Users should be allowed to delete their own item listings
  * When on a `/items/:id` or `/items/current` page
    * Users can delete listings they own through clicking a 'Delete' button

## Reviews

### Create Reviews
* Users should be allowed to leave reviews for listings from other users
  * While on the `/items/:id` page of an item owned by another user
    * Users should be allowed to leave a review if they have not already done so

### Viewing Reviews
* Users should be able to see all the reviews for an item listing
  * While on any `/items/:id` page
    * Users may see reviews for an item left by other users as well as their own reviews if they exist

### Deleting Reviews
* Users should have the option to delete a review they left for a specific item
  * While on another user's `/items/:id` page
    * Users should be able to click a 'Delete' button tied to their review of that item listing