# User-Facing Routes

## `/login`

### Log in page
This page displays a log in form

- `GET /login`
- `POST /login`

## `/signup`
### Sign up page
This page displays a sign up form.

- `GET /signup`
- `POST /signup`

## `/`
For logged out/new users, this page displays demo Wishlists, as well as a navigation bar with login/signup buttons. 
For logged in users, this page redirects to /users/:id/wishlist.

- `GET /`

## `/wishlists`
For logged in users, this page displays the most recent public Wishlists, as well as a navigation bar with a logout button.

- `GET /wishlists`

## `/wishlists/:id`
For logged in users, this page displays a specific Wishlist and its contents, as well as a navigation bar with a logout button. Logged in users can post comments. If the Wishlist belongs to the user, this page will also display edit and delete buttons.  

- `GET /wishlists/:id`
- `GET /wishlists/:id/edit`
- `POST /wishlists/:id/comments`
- `PUT /wishlists/:id`

## `/items/:id`
For logged in users, this page displays a specific item and its contents, as well as a navigation bar with a logout button. If the item belongs to the user, this page will also display an edit button which will allow the user to edit the item and a delete button to allow the user to delete the item. 

- `GET /items/:id/edit`
- `PUT /items/:id`
- `DELETE /items/:id`

## `/favorites/:id`
For logged in users, this page displays a Favorites list and its contents, as well as a navigation bar with a logout button. This page will also display an edit button.

- `GET /favorites/:id`
- `GET /favorites/:id/edit`
- `PUT /favorites/:id`




