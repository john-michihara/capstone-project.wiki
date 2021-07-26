## `users`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string(30) | not null, unique |
| email | string(254) | not null, unique |
| hashedPassword | string | not null |
| profileUrl | string | |

* `user_id` references `users` table
* `category_id` references `categories` table
* `sub_category_id` references `sub_categories` table
* `country_id` references `countries` table