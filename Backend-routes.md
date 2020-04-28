# HTML
- `GET /StaticPagesController#root`
# API Endpoints
## `users`
- `GET /api/user` to sign in the user
- `POST /api/users` to sign up a user

## `session`
- `POST /api/session` to log in a user
- `DELETE /api/session` to log out a user

## `albums`
- `GET /api/users/:user_id/albums` get all the albums a user has
- `GET /api/users/:user_id/albums/:id` get one specific album 
- `POST /api/albums` create a new album
- `PATCH /api/albums/:id` update an existing album

## `photos`
- `GET /api/photos` get all the photos
- `GET /api/photos/:id` get a specific photo
- `POST /api/photos` post a photo

## `comments`
- `GET /api/photos/:photo_id/comments` load all the comments for a photo
- `POST /api/comments` post a comment on a photo's show page
- `DELETE /api/comments/:id` delete a comment

## `tags`
- `POST /api/tags` create a tag for a photo
- `DELETE /api/tags/:id` delete a tag 

