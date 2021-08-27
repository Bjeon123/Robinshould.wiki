# Backend Routes
------------------------------------------
## HTML
* `GET /` `StaticPagesController#root`
------------------------------------------
## API Endpoints
------------------------------------------
### Users
`GET /api/users/:id` return the details of a user's information <br />
`POST /api/users/` signs a user up and logs the user in <br />
`EDIT /api/users/:id` will render the form the user uses to update their information <br />
`PATCH /api/users/:id` will allow user to edit their information <br />
`GET/api/users/:id/watchlist` gets the watchlists of a user <br />
`GET/api/users/:id/portfolio` gets the portfolio of a user <br />`GET/api/users/:id/stock_holding` gets the transaction history of a user <br />

### Session
`POST /api/session` logs in a user with an account <br />
`DELETE api/session` logs a user out of the account <br />

### Stock
`GET /api/stocks/search` custom route gets top 5 stocks that match with the user is searching for <br />
`GET /api/stocks/:id` gets the stock data of a certain stock <br />



