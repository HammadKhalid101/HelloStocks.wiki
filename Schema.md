# Postgres Database Schema

## `users`

|Column Name|Data Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`first_name`|string|not null|
|`last_name`|string|not null|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`buying_power`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_one :portfolio` association with `portfolios` table on `user_id`
* `has_many :watchlists` association with `wacthlists` table on `user_id`

***
## `stocks_crptos`

|Column Name|Data Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed, unique|
|`tikr`|string|not null, indexed, unique|
|`last_price`|decimal|not null|
|`percentage_change`|decimal|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `name, unique: true`
* index on `tikr, unique: true`


***
## `portfolios`

|Column Name|Data Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null|
|`stock_crpto_id`|integer|not null|
|`quantity`|integer|not null|
|`portfolio_value`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* `stock_crypto_id` references `stock_crypto`
* `belongs_to :user` association with `users` table on `user_id`

***
## `watchlists`

|Column Name|Data Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`user_id`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* `belongs_to :user` association with `users` table on `user_id`
* `has_many :watchlists` association with `wacthlist_joins` on `watchlist_id`
* `has_many :stocks` through `watchlists`

***
## `watchlist_joins`

|Column Name|Data Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`watchlist_id`|integer|not null|
|`stock_crypto_id`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `watchlist_id` references `watchlist`
* `stock_crypto_id` references `stock_crpto`

***