### Alpha Advantage Quote Endpoint:
API URL: https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=IBM&apikey=demo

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

### AlphaAdvantage Quote Endpoint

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

