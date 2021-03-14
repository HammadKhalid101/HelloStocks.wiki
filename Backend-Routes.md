## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - Sign Up
### `session`
* `POST /api/session` - Log In
* `DELETE /api/session` - Logout
### `portfolio`
* `GET /api/users/:id/portfolio` - returns the user's entire portfolio
### `stocks`
* `GET /api/stocks/:id` - returns the stock/crypto information
### `trades`
* `POST /api/trades/:id` - buy or sell a stock/crypto
### `watchlist`
* `POST /api/watchlist` - creats a watchlist for user
* `GET /api/watchlist/:id` - returns the user's entire watchlist
* `POST /api/watchlist/:id` - updates a user's watchlist (add/delete stocks or cryptos from watchlist)
* `DELETE /api/watchlist/:id` - deletes a watchlist for user