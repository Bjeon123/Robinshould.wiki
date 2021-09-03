# Backend Routes
------------------------------------------
## HTML
* `GET /` `StaticPagesController#root`
------------------------------------------
## API Endpoints
------------------------------------------
### users
* `GET /api/users/:id` - return the details of a user's information <br />
* `POST /api/users/` - signs a user up and logs the user in <br />
* `PATCH /api/users/:id` - allows user to allocate more funds into their account as well as change information <br />

### session
* `POST /api/session` - logs in a user with an account <br />
* `DELETE api/session` - logs a user out of the account <br />

### stocks
* `POST /api/stocks/` - adds stock into the database <br />
* `GET /api/stocks/:id` - gets the stock data of a certain stock <br />

### watchlists
* `POST /api/watchlists` - creates a new watchlist<br />
* `GET /api/watchlists/:id` - gets watchlist from database by id <br />
* `PATCH /api/watchlists/:id` - edits an existing watchlist <br/>
* `DELETE /api/watchlists/:id` - deletes a watchlist <br/>

### stock_holdings
* `GET /api/stock_holdings` - gets the stocks that the user owns
* `GET /api/holdings/:id` - gets a single stock holding detail 
* `POST /api/stock_holdings` - adds a stock to a users holdings
* `PATCH /api/stock_holdings/:id` - edits stock holding info of a single stock
* `DELETE /api/holdings/:id` - deletes a stock holding associated with a user



