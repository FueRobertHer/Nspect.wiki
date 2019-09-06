#Frontend Routes
Components are organized according to the pattern below:

- Root
  - App
    - Header
    - (main component goes here)
    - Footer

The following routes will be defined in UserAuth:

- /signin
  - SessionForm
- /signup
  - SessionForm


The following routes, defined in App, will render components between Header and Footer.

- /
  - Splash
- /login
  - SessionForm
- /signup
  - SessionForm
- /feed
  - ObservationIndex
    - ObservationIndexItem
- /users/:userId
  - ProfileComponent
  - ChirpIndex
    - ChirpIndexItem


below is bluebird example
- /chirps/new
  - ChirpForm
- /chirps/:chirpId
  - ChirpShow
- /chirps/:chirpId/edit
  - ChirpForm