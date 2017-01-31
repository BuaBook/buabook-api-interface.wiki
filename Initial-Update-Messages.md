When you first connect to the Interface, a number of messages with a response type of `INITIAL_UPDATE` are sent to allow the client to initialise with.

These messages (including the associated `messageType`) are:

* Player, teams, games and leagues information
    * TBC
* The markets currently available with the latest player value
    * `GetTradeSummaryResponse`
* All available orders with current sizes and prices up to the 3rd level of prices
    * `PlayersGetBookResponse`
* Your active orders and positions
    * `OrderListResponse`
    * `GetPositionsResponse`
* Your current balance
    * `GetAccountBalanceSummary`