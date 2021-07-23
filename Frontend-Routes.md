# User-facing routes

### `GET /signup` 
This page displays a signup form.

### `POST /signup`
Submits the form for creating an account. Redirects to `/games` and logs you in.

### `GET /login`
This page displays a log in form

### `POST /login`
Submits the form to log in to an existing account. Redirects to `/games` and logs you in.

### `GET /`
This page redirects to `/games` 

### `GET /games`
This page displays a list of games sorted by genre, as well as a navigation bar with login/signup or logout buttons. If a user is logged in, it also displays the user's shelves.

### `GET /games/:gameId`
This page displays the average review score and reviews, description, and genre for a game, as well as a navigation bar with a login/signup or logout buttons. If a user is logged in, it also displays which shelf the game is on or an add to shelf button and their review or create a review button.

### `GET /user/:userId/shelves`
This page displays a list of games sorted by game shelf for a specific user, as well as a navigation bar with login/signup or logout buttons. 

### `GET /shelves/:shelfId`
This page displays a game shelf and the games associated with the shelf, as well as a navigation bar with login/signup or logout buttons. 

### `POST /shelves/:shelfId/delete`
Deletes a shelf.

### `POST /shelves/:shelfId`
Adds a game to a shelf.


### `POST /shelves/:shelfId/games/:gameId/delete`
Deletes a game from a shelf.

### `GET /users/:userId`
This page displays information about a specific user and their shelves
