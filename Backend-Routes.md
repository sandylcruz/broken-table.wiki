# BrokenTable Routes

## HTML
* `GET /` `StaticPagesController:Root`

## API Endpoints
### `favorites`
* `POST /api/restaurants/:restaurant_id/:favorite` - like a restaurant
* `DELETE /api/restaurants/:restaurant_id/:favorite` - unlike a restaurant

### `reservations`
* `POST /api/restaurants/:restaurant_id/reservations` - create a reservation
* `DELETE /api/restaurants/:restaurant_id/reservations` - cancel a reservation

### `restaurants`
* `GET api/restaurants` - returns relevant restaurants (filtered by data/params)
* `GET api/restaurants/:id` - returns a restaurant by id
* `POST api/restaurants` - creates a restaurant

### `reviews`
* `GET api/reviews` - create a review

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `users`
* `GET /api/users` - returns the user information of displayed reviews and profile information for the User Search feature
* `POST /api/users` - sign up