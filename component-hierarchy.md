# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar
+ `NavBar`
  + Components:
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`

**Note:** All other components are rendered inside of `MainPage`

## Reviews
+ `ReviewIndexContainer` + `ReviewIndex`
  + Route: `/#/dashboard`
  + State: `reviews`, `users`
  + Components:
      + `ReviewIndexItem`
        + State: `reviews[:id]`, `users[:id]`, `ui`

+ `ProfileIndexContainer` + `ReviewIndex`
  + Route: `/#/users/:userId`
  + State: `reviews`, `users`
  + Components:
    + `ReviewIndexItem`
      + State: `reviews[:id]`, `users[:id]`, `ui`

+ `ReviewShowContainer` + `ReviewShow`
  + Route: `/#/reviews/:reviewId`
  + State: `reviews[:id]`, `users[:id]`, `ui`

+ `ReviewFormContainer` + `ReviewForm`
  + Route: `/#/reviews/new`
  + State:`errors.reviewForm`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`

## ReviewSearch
+ `ReviewSearchIndexContainer` + `ReviewSearchIndex`
  + Route: `/#/`
  + State: `ui`
  + Components:
    + `ReviewSearchIndexItem`
    + State: none (will be made with separate ajax)
