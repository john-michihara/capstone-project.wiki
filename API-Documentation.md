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
Returns a list of all deck objects.

`GET /decks/:id`\
Returns a deck object for a specific deck.

`POST /decks`\
Creates a new deck.

`PUT /decks/:id`\
Updates a specific deck.

`DELETE /decks/:id`\
Deletes a specific deck.

## Flashcards
`GET decks/:id/cards`\
Returns a list of all card objects in a specific deck.

`POST /cards`\
Creates a new card.

`PUT /cards/:id`\
Updates a specific card.

`DELETE /cards/:id`\
Deletes a specific deck.

## Ratings
`GET /deck/:id/ratings`\
Returns all rating objects for a specific deck.

`POST /deck/:id/ratings`\
Create a rating for a specific deck.

`PUT /ratings/:id`\
Edit a specific rating.

## Search
`POST /search`
Returns all decks that match the inputted value.