## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - Sign Up
### `session`
* `POST /api/session` - Log In
* `DELETE /api/session` - Logout
### `portfolio`
* `GET /api/portfolio` - returns the user's entire portfolio
### `stocks`
* `GET /api/stocks/:id` - returns the stock/crypto information
### `trades`
* `POST /api/trades/:id` - buy or sell a stock/crypto
### `watchlist`
* `GET /api/watchlist` - returns the user's entire watchlist
* `POST /api/watchlist/:id` - adds a stock/crypto to the user's watchlist
* `DELETE /api/watchlist/:id` - deletes a Stock/Crypto from the user's watchlist