# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
+ `GET /api/reviews/:id` - returns review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `upvotes`
+ `POST /api/upvotes` - upvote a review
+ `DELETE /api/upvotes` - downvote a review

Note: upvotes does not include a `GET` route because we will have these routes render the `api/reviews/show.json.jbuilder` view. See [Sample State](sample-state).

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/feed` - review feed, homepage
+ `/users/:userId` - user profile
+ `/reviews/new` - create a review
+ `/reviews/:reviewId` - review show
+ `/reviews/:reviewId/edit` - update a review