## `users`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`email`           | string    | not null, indexed, unique
`first_name`      | string    | not null
`last_name`       | string    | not null
`zipcode`         | string    | not null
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
`biz_name`        | string    | not null, indexed
`price`           | integer   | not null
`address_1`       | string    | not null, indexed, unique
`address_2`       | string    | optional
`city`            | string    | not null, indexed
`state`           | string    | not null, indexed
`zipcode`         | string    | not null, indexed
`lat`             | float     | not null
`lng`             | float     | not null
`rating`          | integer   | not null
`hours`           | text      | not null
`business_info`   | text      | not null
`phone_number`    | string    | optional
`website`         | string    | optional
`take_out`        | boolean   | 
`credit_card`     | boolean   | 
`bike_parking`    | boolean   | 
`free_wifi`       | boolean   | 
`dogs_allowed`    | boolean   | 
`owner_id`        | integer   | not null, foreign key, indexed
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* belongs_to owner
* has_many reviews
* index on `biz_name`
* index on `address_1, unique: true`
* index on `city`
* index on `state`
* index on `zip`
* index on `owner_id`
* `owner_id` refers to a `user`

## `reviews`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`body `           | text      | not null
`rating`          | integer   | not null
`biz_id`          | integer   | not null, foreign key, indexed
`author_id`       | integer   | not null, foreign key, indexed
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* belongs_to business
* belongs_to author
* index on `biz_id`
* index on `author_id`
* `biz_id` refers to a `business`
* `author_id` refers to a `user`

## `tags`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* index on `name`

## `taggings`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`biz_id`          | integer   | not null, foreign key, indexed
`tag_id`          | integer   | not null, foreign key, indexed
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* index on `[biz_id, tag_id], unique: true`
* index on `tag_id`
* `biz_id` refers to a `business`
* `tag_id` refers to a `tag`
