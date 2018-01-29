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

## Cars
+ `CarIndexContainer` + `CarIndex`
  + Route: `/#/dashboard`
  + State: `cars`, `users`
  + Components:
      + `CarIndexItem`
        + State: `cars[:id]`, `users[:id]`, `ui`

+ `ProfileIndexContainer` + `CarIndex`
  + Route: `/#/users/:userId`
  + State: `cars`, `users`
  + Components:
    + `CarIndexItem`
      + State: `cars[:id]`, `users[:id]`, `ui`

+ `CarShowContainer` + `CarShow`
  + Route: `/#/cars/:carId`
  + State: `cars[:id]`, `users[:id]`, `ui`

+ `ReviewFormContainer` + `ReviewForm`
  + Route: `/#/cars/:carId`
  + State:`errors.reviewForm`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`

## CarSearch
+ `CarSearchIndexContainer` + `CarSearchIndex`
  + Route: `/#/`
  + State: `ui`
  + Components:
    + `CarSearchIndexItem`
    + State: none (will be made with separate ajax)
