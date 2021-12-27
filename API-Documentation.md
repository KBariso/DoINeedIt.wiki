# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Wishlists
For logged in users, this page displays all public Wishlists. 
A logged in user would be able to edit or delete one of their own Wishlists without causing a refresh/redirect.

- `GET /wishlists`
- `GET /wishlists/:id`
- `POST /wishlists/:id/comments`
- `POST /wishlists/:id`
- `DELETE /wishlists/:id`

## Comments
A logged in user may delete one of their own Wishlist comments, removing it from the list of visible Wishlist comments without causing a refresh/redirect.

- `DELETE /comments/:id`

## Items
For logged in users, this page displays a specific item and its contents. 
A logged in user would be able to edit or delete an item without causing a refresh/redirect.

- `GET /items/:id`
- `POST /items/:id`
- `DELETE /items/:id`
