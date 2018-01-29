Wheelio's routes

## Frontend Routes

+ `/login`
+ `/signup`
+ `/` - Homepage
+ `/cars` - Cars search result page
+ `/cars/:carId` car show page

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `cars`
+ `GET /api/cars` - returns relevant cars (filtered by `data`/`params`)
+ `GET /api/cars/:id` - returns car

### `reviews`
+ `PATCH /api/reviews/:id` - update a review
+ `DELETE /api/reviews/:id` - remove a review

### `upvotes`
+ `POST /api/upvotes` - upvote a review
+ `DELETE /api/upvotes` - downvote a review

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/feed` - newly reviewed cars feed, homepage
+ `/users/:userId` - user profile
+ `/cars/:carId` - display a car's page
+ `/reviews/:reviewId/update` - update a review