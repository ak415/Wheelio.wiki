# General
  + App
    + NavBar
    + MainPage
    + Footer

# NavBar
+ `NavBar`
  + Components:
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`

**Note:** All other components are rendered inside of `MainPage`

# Car Page
+ `ReviewIndexContainer` + `ReviewIndex`
  + Route: `/#/car/:id`
  + Components:
      + `ReviewIndexItem`

+ `ReviewShowContainer` + `ReviewShow`
  + Route: `/#/reviews/:id`

+ `ReviewFormContainer` + `ReviewForm`
  + Route: `/#/reviews/:id/new`

# Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`

# CarSearch
+ `CarSearchIndexContainer` + `CarSearchIndex`
  + Route: `/#/cars`
  + Components:
    + `CarSearchIndexItem`
