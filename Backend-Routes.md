## HTML
`GET / StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns user information and reviews that they have made.

* `POST /api/users` - sign up

### `session`

* `POST /api/session` - login
* `DELETE /api/session` - logout

### `businesses`

* `GET /api/biz` - returns all businesses with specific tag
* `GET /api/biz/:biz_id` - returns a specific business

### `reviews`

* `POST /api/biz/:biz_id/reviews` - writes a new review 
* `GET /api/biz/:biz_id/reviews` - returns all reviews for the specific business
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review