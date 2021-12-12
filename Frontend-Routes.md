# User-Facing Routes

## `/login`

### Log in page
This page displays a log in form

- GET /login
- POST /login

## `/signup`
### Sign up page
This page displays a sign up form.

- GET /signup
- POST /signup

## `/`
For logged out/new users, this page displays demo Wishlists, as well as a navigation bar with login/signup buttons. 
For logged in users, this page redirects to /users/:id/wishlist.

- GET /

## `/wishlists`
For logged in users, this page displays the most recent public Wishlists, as well as a navigation bar with a logout button.

- GET /wishlists

## `/wishlist/:id`
For logged in users, this page displays a specific Wishlist and its contents, as well as a navigation bar with a logout button. Logged in users can post comments. If the Wishlist belongs to the user, this page will also display edit and delete buttons.  

- GET /wishlist/:id
- POST /wishlist/:id/comments
- POST /wishlist/:id/edit

## `/items/:id`
For logged in users, this page displays a specific item and its contents. If the item belongs to the user this page will allow the user to edit an item. This page displays the item as well as a navigation bar with a logout button. An edit button and a delete button to allow the user to delete the item. 

- GET /items/:id/edit
- POST /items/:id/edit
- DELETE /items/:id

## `/favorites/:id`
For logged in users, this page displays a specific Wishlist and its contents, as well as a navigation bar with a logout button. This page will also display an edit button.

- GET /favorites/:id
- GET /favorites/:id/edit
- POST /favorites/:id




