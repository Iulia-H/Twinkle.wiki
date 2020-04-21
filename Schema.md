# `users` 

|  Column name  | Data type     | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key|
| `username`     | string     | not null, indexed, unique  |
| `email` | string     |    not null, indexed, unique |
| `session_token` | string     |    not null, indexed, unique|
| `password_digest` | string      |    not null |
| `created_at` | datetime     |    not null |
| `updates_at` | datetime     |    not null |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`


# `albums`
|  Column name  | Data type     | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key|
| `user_id`     | integer     | not null, indexed, foreign key|
| `name` | string     |    not null |
| `created_at` | datetime     |    not null |
| `updates_at` | datetime     |    not null |

- index on `user_id`

# `photos` 

|  Column name  | Data type     | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key|
| `title`     | string     | not null, indexed, unique  |
| `user_id` | integer     |    not null, indexed, foreign_key |
| `album_id` | integer     |    not null, indexed, foreign_key|
| `created_at` | datetime     |    not null |
| `updates_at` | datetime     |    not null |

- index on `user_id`
- index on `album_id`

# `tags` 

|  Column name  | Data type     | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key|
| `body`     | string    | not null, indexed|
| `photo_id`     | integer     | not null, indexed, foreign_key  |
| `created_at` | datetime     |    not null |
| `updates_at` | datetime     |    not null |

- index on `photo_id`


# `comments` 

|  Column name  | Data type     | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key|
| `body` | string    |    not null|
| `author_id` | integer     |    not null, indexed, foreign_key |
| `commented_id`     | integer     | not null, indexed, foreign_key  |
| `commented_type`     | string    | not null, indexed|
| `created_at` | datetime     |    not null |
| `updates_at` | datetime     |    not null |

- index on `author_id`
- index on `commented_id`
- index on pair `commented_type, commented_id`




