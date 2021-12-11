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



