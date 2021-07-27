## Session Routes
`GET /api/auth`\
Returns the user object if the user ID stored in the session is valid. Otherwise, it returns a 401 with a message of "Unauthorized."

`POST /api/auth/login`\
Returns the user object if the user provided credentials that match a user in the database.

`GET /api/auth/logout`\
Returns a message of `"User logged out"` on successful logout.

`POST /api/auth/signup`\
Returns the new user object if the user provided all the required information to create a new user account.

## Decks
`GET /decks`\
Returns the a list of all deck objects