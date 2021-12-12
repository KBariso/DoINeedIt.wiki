# Users Stories

## Users

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my email, username, full name, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form. 
      - So that I can seamlessly access the site's functionality

  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 
      - So that I can try again without needing to refill forms I entered valid data into.

### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the log-in form. 
      - So that I can seamlessly access the site's functionality

  - When I enter invalid data on the log-in form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 
      - So that I can try again without needing to refill forms I entered valid data into.

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the /login page. 
      - So that I can easily log out to keep my information secure.

## Wishlists

### Create Wishlist 
- As a logged in user, I want to be able to create new Wishlists.
  - When I'm on the `/wishlists/new` page:
    - I can add items to and submit a new Wishlist. 
      - So that I can remember and share the things I "need" with other users.

### Viewing Wishlists
- As a logged in or logged out user, I want to be able to view a selection of public Wishlists.
  - When I'm on the `/wishlists` page:
    - I can view the ten most recently posted public Wishlists. 
      - So that I can read and interact with public Wishlists.

- As a logged in or logged out user, I want to be able to view a specific WishList and its associated items and comments.
  - When I'm on the `/wishlists/:id` page:
    - I can view the content of the specific Wishlist, as well as the associated items, comments, and Wishlist Summary(item count, total price of list, and which items have been purchased). 
      - So that I can read and interact with the wants and needs of other users and add my own comments.

### Updating Wishlists  
- As a logged in user, I want to be able to edit my Wishlist by clicking an "Edit" button associated with the Wishlist anywhere that Wishlist appears.
  - When I'm on the `/wishlists`, `/wishlists/:id`, or `/users/:id/wishlists` pages:
    - I can click "Edit" to make permanent changes to Wishlists I have posted. 
      - So that I can fix any errors or make appropriate changes in my Wishlists.

### Deleting Wishlists
- As a logged in user, I want to be able to delete my Wishlists by clicking a "Delete" button associated with the Wishlist anywhere that Wishlist appears.
  - When I'm on the `/wishlists`, `/wishlists/:id`, or `/users/:id/wishlists` pages:
    - I can click "Delete" to permanently delete a Wishlist I have posted. 
      - So that when I no longer need or want a Wishlist, I can delete it. 

## Favorites
- As a logged in user, I want to be able to "favorite" an item from any Wishlist.
  - When I'm on the `/wishlists`, `/wishlists/:id`, or `/users/:id/wishlists` pages:
    - I can click "Favorite" to add that item to my Favorites list. 
      - So that I can save that specific item.
 