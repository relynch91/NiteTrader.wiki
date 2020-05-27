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
| `changePercent'| float | not null |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |