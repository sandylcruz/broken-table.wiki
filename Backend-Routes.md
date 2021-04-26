# BrokenTable Routes

## HTML
* `GET /` `StaticPagesController:Root`

## API Endpoints
### `favorites`
* `POST /api/likes` - like a restaurant
* `DELETE /api/likes/:id` - unlike a restaurant

### `reservations`

### `restaurants`
* `GET api/restaurants` - returns relevant restaurants (filtered by data/params)
* `GET api/restaurants/:id` - returns a restaurant by id
* `POST api/restaurants` - creates a restaurant

### `reviews`

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `users`
* `GET /api/users` - returns the user information of displayed reviews and profile information for the User Search feature
* `POST /api/users` - sign up