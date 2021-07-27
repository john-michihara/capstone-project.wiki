## User Accounts
### As a user, I can sign up for an account so that I can access the site's features.
* There is a sign up form at `/signup` with fields for email and password that are clearly labelled
* There are fields to confirm the inputted email and password to make sure the user's information is correct
* There are error validations to inform the user of any sign up issues
### As a user, I can log in to the site if I have an existing account.
* There is a log in form at `/login` with inputs for email and password
* There are error validations to inform the user of any log in issues
* The validations do not specify if the error occurred due to the email or password field
### As a user, I can click a demo button so that I can access the site quickly without creating an account.
* There are clearly marked demo buttons on the log in and sign up forms for easy access

***

## Decks
### As a user, I can create decks so that I can organize my flashcards.
* There is a button in the navigation bar that creates a deck
* There are fields to give the newly created deck a title and description
* There is an option to make the deck visible to all users
### As a user, I can edit or delete my decks.
* There is an edit button on the `/decks/:id` page that directs a user to `/decks/:id/edit` to allow the user to change a deck's details
* There is a delete button on the `/decks/:id` page that allows a user to delete a deck and its contained flashcards
* There is a prompt to verify if the user would like to proceed with the deletion
### As a user, I can view decks created by others so that I can add the decks to my collection.
* There is a page at `/decks` (or search result page at `/search`) to view public decks
* There is a button that allows the user to add the public deck to their personal collection
* Decks that are marked private will not be shown on the public decks page
### As a user, I can view the decks I have created and also decks that I have added to my collection.
* There is a button in the navigation bar that shows recently created or added decks in a dropdown
* There is a button in the dropdown that directs a user to a page with all of their created decks
* Decks that have been added to the collection will also appear at that page

***

## Flashcards
### As a user, I can create flashcards within a deck so that I can quiz myself.
* There is a clear form at `/decks/:id/edit` for creating flashcards; each flashcard will have a field for the front content and a field for the back content
* There is a button to add an optional image (url) to the flashcard
* The form will start with several empty flashcards, but there is also a button to add another flashcard to the deck
### As a user, I can edit and delete flashcards.
* There is an edit button on the `decks/:id` page that directs a user to `decks/:id/edit` to edit a flashcard's content
* There is an edit button page during the quiz mode at `decks/:id/quiz` that allows a user to edit a flashcard while studying
* There is a delete button on the `decks/:id/edit` form that allows a user to delete an unwanted flashcard
### As a user, I can view all of the flashcards in a deck.
* The flashcards of a deck can be viewed in the deck's specific page at `/decks/:id` and in the edit page at `/decks/:id/edit`
### As a user, I can quiz myself by viewing the flashcards of a deck sequentially and "flipping" the cards to see both the front and back content
* There is a button on the `/decks/:id` page that directs a user to `/decks/:id/quiz` and starts the quiz mode
* There is a button on the `/decks/:id/quiz` page that reveals the back content of a card after showing the front content
* There are also progress buttons that a user can press to indicate how well the flashcard was answered
* The progress buttons will also continue the quiz mode by showing the next flashcard

***

## Reviews
### As a user, I can see the rating score of a deck to determine how popular a certain deck is.
* There is a rating section on a specific deck page at `/decks/:id` that displays the average rating score and the number of ratings
### As a user, I can give one rating to a public deck so that I can contribute to the deck's overall rating.
* There is a "Leave a rating" link that allows the user to indicate how many stars (1 - 5) to give a public deck
* Users can update their rating by clicking the "Update your rating link" in the public deck page

***

## Search
### As a user, I can search for public decks by title or description so that I can find decks to add to my collection.
* There is a search bar in the navigation bar that allows the user to type a keyword for a search
* Upon click, the user is redirected to `/search` where the search results that include the inputted keyword are displayed
* The results are clickable and lead to the specific deck's page