## Organization for Frontend Components:
--------------------------
* Root
    * App
        * `Navbar Header`
            * `Account Settings`
                * `Wallet`
                * `Transactions`
        * `SearchBar`
        * `Portfolio`
        * `Watchlist`
        * `News`
## If Not Logged In
* `/`
    * `Splash Header`
        * `Login`
        * `Logout`
        * `Demo User`
    * `Splash Body`

## If Signed In
* `/userId`
    * `Header`
    * `SearchBar`
    * `Portfolio`
    * `Watchlists`
    * `News`
*  `/userId/stocks/:id`
    * `StockData`
    * `TransactionForm`
* `/userId/account`
    * `TransactionHistory`
    * `LinkToEdit`
* `/userId/account/edit`
    * `UpdateUserInfoForm`
    * `UpdateFundsForm`


