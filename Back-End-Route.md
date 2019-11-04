# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `Board`
* `GET /api/users/boards` - returns relevant boards (filtered by data/params)
* `GET /api/users/:id/boards` - returns board belongs to a user
* `GET /api/boards/:id` - returns board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - remove a board
### `Pin`
* `GET /api/pins` - returns relevant pins (filtered by data/params)
* `GET /api/pins/:id` - returns pin
* `POST /api/pins` - creates a pin
* `PATCH /api/pins/:id` - edit a pin
* `DELETE /api/pin/:id` - remove a pin
