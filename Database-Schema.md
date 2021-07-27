![Database Schema with dbdiagram.io](https://i.ibb.co/FqXY2fj/Flashcard-App.png)

## `users`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string(30) | not null, unique |
| email | string(254) | not null, unique |
| hashedPassword | string | not null |
| profileUrl | string(2048) | |

## `folders`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string(60) | not null |
| userId | integer | not null |

* `userId` references `users` table

## `decks`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string(60) | not null |
| description | string(135) | |
| public | boolean | not null |
| creatorId | integer | not null |
| folderId | integer | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `creatorId` references `users` table
* `folderId` references `folders` table

## `collection`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| deckId | integer | not null |

* `userId` references `users` table
* `deckId` references `decks` table

## `cards`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| front | text | not null |
| back | text | not null |
| imageUrl | string(2048) | |
| audioUrl | string(2048) | |
| deckId | integer | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `deckId` references `decks` table

## `ratings`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null |
| deckId | integer | not null |
| rating | integer | not null |

* `userId` references `users` table
* `deckId` references `decks` table