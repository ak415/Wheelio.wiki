Wheelio's routes

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/feed` - newly reviewed cars feed, homepage
+ `/users/:userId` - user profile
+ `/cars/:carId` - display a car's page
+ `/reviews/:reviewId/update` - update a review

---

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `cars`
+ `GET /api/cars` - returns the user information for the Car Search feature (filtered by data/params)
+ `GET /api/cars/:id` - returns car

### `reviews`
+ `GET /api/carId/reviews` - returns appropriate reviews filtered by car_id
+ `GET /api/reviews/:id` - returns a review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - update a review
+ `DELETE /api/reviews/:id` - remove a review