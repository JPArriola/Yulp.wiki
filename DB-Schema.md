## `users`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`email`           | string    | not null, indexed, unique
`first_name`      | string    | not null
`last_name`       | string    | not null
`session_token`   | string    | not null, indexed, unique
`password_digest` | string    | not null
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* has_many reviews
* has_many businesses
* index on `email, unique: true`
* index on `session_token, unique: true`

## `businesses`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`business_name`   | string    | not null, indexed
`price`           | integer   | not null
`address`         | string    | not null, indexed, unique
`rating`          | integer   | not null
`hours`           | text      | not null
`business_info`   | text      | not null
`phone_number`    | string    | optional
`website`         | string    | optional
`owner_id`        | integer   | not null, foreign key, indexed
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* belongs_to owner
* has_many reviews
* index on `business_name`
* index on `address, unique: true`
* index on `owner_id`
* `owner_id` refers to a `user`

## `reviews`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`body `           | text      | not null
`rating`          | integer   | not null
`business_id`     | integer   | not null, foreign key, indexed
`author_id`       | integer   | not null, foreign key, indexed
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* belongs_to business
* belongs_to author
* index on `business_id`
* index on `author_id`
* `business_id` refers to a `business`
* `author_id` refers to a `user`