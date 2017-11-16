Tables:
- users
  - username
  - password_digest
  - auth_token
  - saved events
  - manage events
  - tickets

- events
  - location
  - price, default free
  - organizer_id (foreign key to user)
  - url
  - favorited?
  - start date (date and time)
  - end date (date and time)
  - image
  - description
  - public, default true
  - event type
  - event topic

