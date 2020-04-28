The main page will be organized in this manner: 
- `Root`
  * `App`
     + `Nav Bar` 
     + Main component
     + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

- `/`
   * Home page

- `/login`
   * Session Form

- `/signup`
   * SessionForm

- `/users/:userId`
   * Profile

- `/users/:userId/albums`
   * Albums of one user

- `/picture/new`
   * Picture Form

- `/pictures/`
   * All pictures

- `/picture/:id/edit`
   * Edit picture form

- `/album/:albumId/pictures`
   * Pictures from one album
