# BaaS: AppWrite

This project uses AppWrite for a BaaS (Backend as a Service) to host the projects database and run the sever-less functions

# Endpoints

## GET Stock Price History

> Note: Currently the database only has up-to-date data for 'QQQ' while it is still in testing

### Base endpoint
`https://65f7764db2fafbd9238d.appwrite.global/stocks`

### Query params

`symbol` **required** - the symbol of the stock to get the data for

`timeseries` - the interval of the data
  - Default: "WEEKLY"
  - Options: "DAILY", "WEEKLY", "MONTHLY"

`length` - the number data points to get (i.e. a length of 10 set to "DAILY" timeseries will return the last 10 business days stock data)
  - Default: 52
  - Max length: 104 (max 2 years if using a WEEKLY timeseries)

`offset` - shift the date window of price data by number of `timeseries` units
  - Default: 0 (starting querying window of data from today)
  - Max offset: unlimited (however the database will not hold data older than 2 years)

### Example
```
https://65f7764db2fafbd9238d.appwrite.global/stocks?symbol=AAPL&timeseries=DAILY&length=1&offset=1
```
- Returns AAPL (`symbol=AAPL`) price data for yesterday (`offset=1`)
- Due to the `offset=1` has it decrement in `timeseries=DAILY` units by one
- And only returns 1 price data point due to `length=1`

## GET Crypto Price History

> Note: the crypto collection has no data yet so nothing to query

### Base endpoint
`https://65f7764db2fafbd9238d.appwrite.global/crypto`

### Query params

`symbol` **required** - the symbol of the coin to get the data for

`timeseries` - the interval of the data
  - Default: "WEEKLY"
  - Options: "DAILY", "WEEKLY", "MONTHLY"

`length` - the number data points to get (i.e. a length of 10 set to "DAILY" timeseries will return the last 10 business days crypto coin data)
  - Default: 52
  - Max length: 104 (max 2 years if using a WEEKLY timeseries)

`offset` - shift the date window of price data by number of `timeseries` units
  - Default: 0 (starting querying window of data from today)
  - Max offset: unlimited (however the database will not hold data older than 2 years)

### Example
- Refer to the Stock example as both endpoints have the exact same features
- ...but there is no crypto price history yet in the database
