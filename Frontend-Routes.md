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
This page redirects to `/games` for users that aren't logged in. Redirects to `/shelves` for logged in users.

### `GET /games`
This page displays a list of games sorted by genre, as well as a navigation bar with login/signup or logout buttons. If a user is logged in, it also displays the user's shelves.

### `GET /games/:gameId`
This page displays the average review score and reviews, description, and genre for a game, as well as a navigation bar with a login/signup or logout buttons. If a user is logged in, it also displays which shelf the game is on or an add to shelf button and their review or create a review button.

### `GET /shelves`
This page displays a list of games sorted by game shelf for a logged in user, as well as a navigation bar with login/signup or logout buttons. 

### `GET /shelves/:shelfId`
This page displays a game shelf and the games associated with the shelf, as well as a navigation bar with login/signup or logout buttons. 

### `POST /shelves/delete`
Deletes a shelf.

### `POST /shelves/:shelfId`
Adds a game to a shelf.

### `POST /shelves/deleteGame`
Deletes a game from a shelf.

### `POST /shelves/move`
Moves a game between shelves

### `GET /genres/:genreId`
View games under a specific genre