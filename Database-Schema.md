## `users`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string(30) | not null, unique |
| email | string(254) | not null, unique |
| hashedPassword | string | not null |
| profileUrl | string | |

## `decks`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string(30) | not null |
| public | boolean | not null |
| creatorId | int | not null |
| folderId | int | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `creatorId` references `users` table
* `folderId` references `folders` table

## `cards`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| front | text | not null |
| back | text | not null |
| imageUrl | string(2056)?? | |
| audioUrl | string(2056)?? | |
| deckId | int | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `deckId` references `decks` table
