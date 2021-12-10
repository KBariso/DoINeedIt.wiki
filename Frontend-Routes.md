###`/login`
Log in page
This page displays a log in form

GET /login
POST /login

###`/signup`
This page displays a signup form.

Sign up page
GET /signup
POST /signup

###`/`
For logged out / new users, this page displays demo Wishlist, as well as a navigation bar with login/signup buttons. 

For logged in userss  this page redirects to / ers/:id.wauxTweet has an update and delete button if it belongs to the currently logged in user. Logged in users can FauxLike the FauxTweets on this page.

GET /


POST /fauxtweets/:id/fauxlikes
DELETE /fauxtweets/:id/fauxlikes


