### Database Stock Schema for stock api calls
Alpha Advantage Quote Endpoint:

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

# Database Schema

## **`users`**

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer| not null, primary key |
| `symbol`| string| not null, indexed, unique|
| `open`| string| not null, indexed, unique|
| `low`| string| not null |
| `price`| string| not null, indexed, unique|
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |