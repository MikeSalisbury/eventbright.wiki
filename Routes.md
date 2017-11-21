# Routes

## HTML
* `GET /StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` => returns user information
* `POST /api/users` => new user signup
* `PATCH /api/users/:id/edit` => update user

### `session`
* `POST /api/session` => log in
* `DELETE /api/session` => log out

### `events`
* `GET /api/events` => returns all relevant event information
* `GET /api/events/:id` => returns event
* `POST /api/events` => creates event
* `PATCH /api/events/:id` => updates event
* `DELETE /api/events/:id` => deletes event

### `bookmarks`
* `POST /api/bookmarks` => bookmarks events
* `DELETE /api/bookmarks/:id` => removes bookmark for event


### `registrations`
* `POST /api/registrations` => register for event
* `DELETE /api/registrations/:id` => unregister from event

## Frontend Routes
* `/login` => login page
* `/signup` => signup page
* `/events` => events index page
* `/events/:id` => events show/registration page
* `/events/new` => new eventForm page
* `/events/:id/edit`=> event update page
* `/users/:id` => user profile page