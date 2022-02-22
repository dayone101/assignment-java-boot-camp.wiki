# Get user info - Response
```json
{
    "id": 1,
    "username": "tester1",
    "address": "bangkok",
    "wallet": 700.0
}
```
# Get all products - Response
```json
[
    {
        "id": 1,
        "name": "horse red pen",
        "detail": "red pen from horse",
        "price": 5.0
    },
    {
        "id": 2,
        "name": "horse blue pen",
        "detail": "blue pen from horse",
        "price": 5.0
    }
]
```
# Search products by name - Response
```json
[
    {
        "id": 5,
        "name": "rotring mechanical pencil",
        "detail": "mechanical pencil from rotring",
        "price": 200.0
    }
]
```
# Get product's detail - Response
```json
{
    "id": 9,
    "name": "no brand ruler",
    "detail": "normal no brand ruler",
    "price": 5.0
}
```
# Add to cart - Request
```json
{
    "userId": 1,
    "productId": 4
}
```
# Add to cart - Response
```
item added
```
# See cart - Response
```json
{
    "products": [
        {
            "id": 4,
            "name": "rotring black pen",
            "detail": "luxury black pen from rotring",
            "price": 500.0
        }
    ],
    "itemsCount": 1,
    "total": 500.0
}
```
# Checkout - Request
```json
{
    "userId": 1,
    "paymentMethod": "wallet"
}
```
# Checkout - Response
```json
{
    "orderId": 1,
    "userId": 1,
    "username": "tester1",
    "address": "bangkok",
    "itemsCount": 1,
    "total": 500.0,
    "products": [
        {
            "id": 4,
            "name": "rotring black pen",
            "detail": "luxury black pen from rotring",
            "price": 500.0
        }
    ],
    "paymentMethod": "wallet"
}
```
# get purchased history - Response
```json
[
    1
]
```
# get purchased order summary - Response
```json
{
    "orderId": 1,
    "userId": 1,
    "username": "tester1",
    "address": "bangkok",
    "itemsCount": 1,
    "total": 500.0,
    "products": [
        {
            "id": 4,
            "name": "rotring black pen",
            "detail": "luxury black pen from rotring",
            "price": 500.0
        }
    ],
    "paymentMethod": "wallet"
}
```
