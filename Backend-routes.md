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
- `GET /api/user/albums` get all the albums a user has
- `GET /api/user/albums/:id` get one specific album 
- `POST /api/albums` create a new album
- `PATCH /api/albums/:id` update an existing album

## `photos`
- `GET /api/photos` get all the photos
- `GET /api/photos/:id` get a specific photo
- `POST /api/photos` post a photo

## `comments`
- `GET /api/comments` load all the comments for a photo
- `POST /api/comments` post a comment on a photo's show page
- `DELETE /api/photo/comments/:id` delete a comment

## `tags`
- `POST /api/photos/tag` create a tag for a photo
- `DELETE /api/photo/tag` delete a tag 

