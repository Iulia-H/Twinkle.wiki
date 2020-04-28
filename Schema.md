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
- one user will have many: `albums` , `photos`, `comments`


# `albums`
|  Column name  | Data type     | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key|
| `user_id`     | integer     | not null, indexed, foreign key|
| `name` | string     |    not null |
| `created_at` | datetime     |    not null |
| `updates_at` | datetime     |    not null |

- index on `user_id`
- `user_id` will reference the users table
- an `album` will belong to one `user`
- an `album` will have many `photos`

# `photos` 

|  Column name  | Data type     | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key|
| `title`     | string     | not null, indexed|
| `user_id` | integer     |    not null, indexed, foreign_key |
| `album_id` | integer     |    not null, indexed, foreign_key|
| `created_at` | datetime     |    not null |
| `updates_at` | datetime     |    not null |

- index on `user_id`
- index on `album_id`
- `user_id` will reference the `users` table
- `album_id` will reference the `albums` table
- a `photo` has to belong to a `user` but can optionally belong to an `album`
- a `photo` can optionally have `tags` or `comments`

# `tags` 

|  Column name  | Data type     | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key|
| `body`     | string    | not null, indexed|
| `photo_id`     | integer     | not null, indexed, foreign_key  |
| `created_at` | datetime     |    not null |
| `updates_at` | datetime     |    not null |

- index on `photo_id`
- `photo_id` will reference the `photos` table
- a `tag` will belong to many photos and will have many `photos` associated with it

# `comments` 

|  Column name  | Data type     | Details |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key|
| `body` | string    |    not null|
| `author_id` | integer     |    not null, indexed, foreign_key |
| `photo_id`     | integer     | not null, indexed, foreign_key  |
| `created_at` | datetime     |    not null |
| `updates_at` | datetime     |    not null |

- index on `author_id`
- index on `photo_id`
- `author_id` will reference the `users` table
- `photo_id` will reference the `photos` table
- a `comment` has to belong to a `user` and a `photo`





