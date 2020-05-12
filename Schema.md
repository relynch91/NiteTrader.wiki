# Database Schema

## **`users`**

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `username`     | string      |   not null, indexed, unique     |
| `email` | string      |    not null, indexed, unique     |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique     |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## **`stories`**

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `title`    | string | not null, indexed, unique |
| `body`     | string      |   not null |
| `author_id` | integer      |    not null, indexed, foreign key |
| `category_id` | string | not null, indexed, foreign key |
| `date` | datetime | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`
* `category_id` references `categories`
* index on `title, unique: true`
* index on `author_id`
* index on `category_id`


## **`comments`**

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `body`     | string      |   not null |
| `author_id` | integer      |    not null, indexed, foreign key |
| `story_id` | integer | not null, indexed, foreign key |
| `date` | datetime | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`
* `story_id` references `stories`
* index on `author_id`
* index on `story_id`


## **`follows`**

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `follower_id`     | integer      |   not null, indexed, foreign key |
| `followed_id` | integer      |    not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `follower_id` references `users` and the current user
* `followed_id` references `users` and the user to be followed
* index on `follower_id`
* index on `followerd_id`


## **`claps`**

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `user_id`     | string      |   not null, indexed, foreign key |
| `story_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `story_id` references `stories`
* index on `user_id`
* index on `story_id`


## **`categories`**

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `title`     | string      |   not null, indexed, unique |
| `description` | string      |    not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title, unique: true`