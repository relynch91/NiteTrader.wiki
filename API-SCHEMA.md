### Alpha Advantage Quote Endpoint:
API URL: https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=IBM&apikey=demo
| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | string| not null, primary key |
| `symbol`| string| not null, indexed, unique|
| `open`| float| not null|
| `low`| float| not null |
| `price`| float| not null|
| `volume`| integer | not null |
| `change`| float | not null |
| `changePercent`| float | not null |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |



{

    "_id": "5ebca0a9f3e535f4f625a820",
    "symbol": "GOOG",
    "open": 15,
    "low": 114.85,
    "price": 100,
    "volume": 3153277,
    "change": -4.53,
    "changePercent": -3.7668,
    "__v": 0
}

{
"Global Quote": {
"01. symbol": "IBM",
"02. open": "123.9400",
"03. high": "125.8300",
"04. low": "123.4700",
"05. price": "125.5400",
"06. volume": "5725163",
"07. latest trading day": "2020-05-27",
"08. previous close": "121.7600",
"09. change": "3.7800",
"10. change percent": "3.1045%"
}
}

***
### Alpha Advantage Time Series IntraDay
API URL: https://www.alphavantage.co/query?function=TIME_SERIES_INTRADAY&symbol=IBM&interval=15min&apikey=demo

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `Meta Data`| Object| not null|
| `Time Series`| string| not null|
| `Date`| string| not null |
| `open`| float| not null|
| `high`| integer | not null |
| `low`| float | not null |
| `close`| float | not null |
| `volume`| integer | not null |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |

{
    "Meta Data": {
    "1. Information": "Intraday (5min) open, high, low, close prices and volume",
    "2. Symbol": "IBM",
    "3. Last Refreshed": "2020-05-27 16:00:00",
    "4. Interval": "5min",
    "5. Output Size": "Compact",
    "6. Time Zone": "US/Eastern"
},
    "Time Series (5min)": {
    "2020-05-27 16:00:00": {
        "1. open": "125.3200",
        "2. high": "125.6100",
        "3. low": "125.3100",
        "4. close": "125.5300",
        "5. volume": "180472"
    }
}}

***
### Alpha Advantage Time Series Weekly
API URL: https://www.alphavantage.co/query?function=TIME_SERIES_INTRADAY&symbol=IBM&interval=5min&apikey=demo

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `Meta Data`| Object| not null|
| `Time Series`| string| not null|
| `Date`| string| not null |
| `open`| float| not null|
| `high`| integer | not null |
| `low`| float | not null |
| `close`| float | not null |
| `volume`| integer | not null |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |

{
    "Meta Data": {
    "1. Information": "Weekly Prices (open, high, low, close) and Volumes",
    "2. Symbol": "IBM",
    "3. Last Refreshed": "2020-05-27",
    "4. Time Zone": "US/Eastern"
},
    "Weekly Time Series": {
      "2020-05-27": {
      "1. open": "121.3000",
      "2. high": "125.8300",
      "3. low": "121.0101",
      "4. close": "125.5400",
      "5. volume": "11192599"
      },
    }
}