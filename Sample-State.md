```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "sam@gmail.com",
                fname: "Sam",
                lname: "Jeon"
            },
            2: {
                id: 2,
                email: "justin@gmail.com",
                fname: "Justin",
                lname: "Rivera"
            }
        },
        watchlists: {
            1: {
                id: 1,
                name: "Tech Stocks",
                user_id: 1,
                stock_ids: [3,23,18]
            },
            1: {
                id: 2,
                name: "Growth Stocks",
                user_id: 1,
                stock_ids: [46,10,12]
            }
        },
        stocks: {
            3: {
                id: 3,
                ticker_symbol: "AMD",
                company_name: "Advanced Micro Devices"
            },
            10: {
                id: 10,
                ticker_symbol: "FB",
                company_name: "Facebook"
            },
            12: {
                id: 12,
                ticker_symbol: "MSFT",
                company_name: "Microsoft"
            },
        },
        stock_holding: {
            1: {
                id: 1,
                user_id: 1,
                stock_id: 10,
                price_bought: 164.50,
                shares_bought: 200,
                price_sold: null
            },
            2: {
                id: 2,
                user_id: 1,
                stock_id: 23,
                price_bought: 64.23,
                shares_bought: 130,
                price_sold: 56.50
            }
        },
        Portfolio: {
            1: {
                id: 1,
                user_id: 1,
                stock_ids: [10,15]
            },
            1: {
                id: 2,
                user_id: 2,
                stock_ids: [11,32]
            },
        },
    },
    ui: {
        loading: false,
        modal: "signup"
    },
    session: {
        user_id: 1,
    }
}
```