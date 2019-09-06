# Frontend Routes
Components are organized according to the pattern below:

- `Root`
  - `App`
    - `Header`
    - (main component goes here)
    - `Footer`

The following routes, defined in App, will render components between Header and Footer.

- `/`
  - `Splash`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/home`
  - `SubNav`
  - `ObservationIndex`
    - `ObservationIndexItem`
- `/people`
  - `UserIndex`
    - `UserIndexItem`
- `/people/:userId` (the actual site uses both id and username)
  - `SubNav`
  - `ProfileComponent`
  - `ChirpIndex`
    - `ChirpIndexItem`
- `/observation/upload`
  - `ObservationForm`
- `/observations/`
  - `Map`
  - `ObservationIndex`
    - `ObservationIndexItem`
- `/observations/:id`
  - `ObservationShow`
  - `IdentificationIndex`
    - `IdentificationIndexItem`
- `/observation/:id/edit`
  - `ObservationForm`
- `/observations/:username`
  - `SubNav`
  - `ObservationIndex`
    - `ObservationIndexItem`
  - `CommentIndex`
    - `CommentIndexItem`
  - `CommentForm`
  - `IdentificationForm` (NB: comment form and id form might be one form)
