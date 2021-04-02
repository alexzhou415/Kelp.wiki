# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns user 
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `businesses`
* `GET /api/businesses` - returns relevant businesses (filtered by `data`/`params`)
* `GET /api/businesses/:id` - returns business
* `POST /api/businesses` - creates a business
* `PATCH /api/businesses/:id` - edits a business
* `DELETE /api/businesses/:id` - removes a business

### `reviews`
* `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
* `GET /api/reviews/:id` - returns review
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - removes a business

### `tags`
* `GET /api/tags` - returns relevant tags (filtered by `data`/`params`)





