# Backend Routes

## HTML
- `GET / StaticPagesController#root`

## API Endpoints
### `Users`
- `GET /api/users`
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
- `GET /api/observations/:id/` - returns relevant identification (filtered by `data`/`params`) *not sure if needed*
- `GET /api/observations/:id/` - returns observation *not sure if needed*
- `POST /api/observations/:id/` - creates an observation
- `PATCH /api/observation/:id/` - edit an observation
- `DELETE /api/observation/:id/` - removes an observation