# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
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
    * I can log out of my account and be redirected to a the landing page.
      * So that I can easily log out to keep my information secure.


## Art pieces

### Create/Read Art Piece

* A add your art button in the navigation is present. When clicked it will prompt login, if user is not logged in.
* As a logged in user I would like to be able to put my artwork on the site.
  * When I first attempt to add my art work:
    * I am redirected to a page where I am required to fill out my artist profile with required: name, inspirational quote, location, about me small bio and click submit
    * I am redirected to my artist profile page with my info and a "add art" button
    * Pressing "add art" takes me to a new page where I am able to upload at least one and up to 5 pictures of my art piece along with a name, description and price.
    * Hitting submit on the art piece will redirect me to the new art piece details page.
  * When I already have a artists profile created:
    * When I click the "add my art" in the navigation I am redirected to a new page where I am able to upload at least one and up to 5 pictures of my art piece along with a name, description and price.
    * Hitting submit on the art piece will redirect me to the new art piece details page.

### Update/Delete Art Piece
 * As a logged in user who is a designated artist with art submitted under the profile button there will be a link to "manage my art"
    * Clicking "manage my art" with take artist to a page with all their art with "update" and "delete" button appearing under each piece of art they've added.
    * Clicking delete will open and confirmation and clicking yes will delete the art piece from the database
    * Clicking update will take them to a "Update your Art Piece" page where name, description, and price can be updated.

## Wish List

### Read wishlist

* There will be a link in the navigation to a user's wishlist.
    * Clicking this button will redirect user to their wishlist which displays all current art pieces they've added to their wishlist.

### Add to/ delete from wishlist

* There will be a button in the art details page labeled "add to wishlist" for all users except for the artist who posted the piece of art.
    * Clicking this button will add the piece of art to the user's wish list and change the button to "remove from wishlist" and redirect user to their wishlist where they can view their wish list.
    * The "remove from wishlist" button on the art details page will remove the piece from the user's wishlist after a modals asks them to confirm
    * Their will also be a "remove from wishlist" button under every piece of art in the user's wishlist which upon pressing will delete the art piece from the user's wishlist after a modal confirmation and render the wishlist page wit the art piece they just deleted


 

