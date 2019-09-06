# Backend Routes

## HTML
- `GET / StaticPagesController#root`

## API Endpoints

### `Users`
- `GET /api/users` - returns relevant users (filtered or unfiltered by `data`/`params`)
- `Get /api/users/:id` - returns user
- `POST /api/users` - sign up
- `PATCH /api/users/:id` - edit user

### `Session`
- `POST /api/session` - log In
- `DELETE /api/session` - log out

### `Observations`
- `GET /api/observations` - returns relevant observations (filtered by `data`/`params`)
- `GET /api/observations/:id` - returns observation
- `POST /api/observations` - creates an observation
- `PATCH /api/observation/:id` - edit an observation
- `DELETE /api/observation/:id` - removes an observation

### `Identifications`
- `POST /api/observations/:id/identifications` - creates an identification for an observation
- `PATCH /api/identifications/:id` - edit an identification
- `DELETE /api/identifications/:id` - removes an identification

### `Comments`
- `POST /api/observation/:id/comments` - creates a comment on an observation
- `PATCH /api/observation/:id` - edit a comment
- `DELETE /api/comments/:id` - removes a comment