# User-facing routes

## `/signup`
This page displays a signup form.
 * `GET /signup`
 * `POST /signup`

## `/login`
This page displays a log in form
 * `GET /login`
 * `POST /login`

## `/`
This page redirects to `/games` 
 * `GET /`

## `/games`
This page displays a list of games sorted by genre, as well as a navigation bar with login/signup or logout buttons. If a user is logged in, it also displays the user's shelves.
 * `GET /games`


## `/games/:gameId`
This page displays the average review score and reviews, description, and genre for a game, as well as a navigation bar with a login/signup or logout buttons. If a user is logged in, it also displays which shelf the game is on or an add to shelf button and their review or create a review button.

 * `GET /games/:gameId`
 * `POST /shelves/:shelfId`

## `user/:userId/shelves`
This page displays a list of games sorted by game shelf for a specific user, as well as a navigation bar with login/signup or logout buttons. 
 * `GET /shelves/
 * `POST /shelves/
 * `DELETE /shelves/:shelfId


## `shelves/:shelfId`
This page displays a game shelf and the games associated with the shelf, as well as a navigation bar with login/signup or logout buttons. 
 * `GET /shelves/:shelfId`
 * `POST /shelves/:shelfId/:gameId/delete`

