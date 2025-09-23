
## 2. Create a new order
```
POST /order
{
    "total_price": 1000.50,
    "customer_id": 100
}

Response=201
{
    "id": 1,
    "total_price": 1000.50,
    "customer_id": 100
}

```