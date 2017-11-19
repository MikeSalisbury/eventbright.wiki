#Functional Component Hierarchy
* `Root`
  + `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## NavBar
* `NavBar`
  + Components:
    - `SessionButtonsContainer and SessionButtons`
    - State: `session`
All other components will be rendered in `mainPage`

## Events
* `EventIndexContainer` + `EventIndex`
  + Route: `/#/events`
  + State: `events`, `users`
  + Components:
    - `EventIndexItem`
      - State: `events[:id]`, ui
* `ProfileIndexContainer` + `EventIndex`
  + Route: `/#/users/:userId`
  + State: `events`, `users`
  + Components:
    - EventIndexItem
      - State: events[:id], users[:id], ui
* `EventShowContainer` + `EventShow`
  + Route: `/#/events/:eventId`
  + State: `events[:id]`, ui
* `EventFormContainer` + `EventForm` 
  + Route: `/#/events/new`
  + State: errors.eventForm

## Session
* `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`


