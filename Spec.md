The sensor node will report to the URL set in environment variable BACKEND_URL/push_congestion (as defined [here](https://github.com/blockchainfintech/backend/wiki)) every 60 seconds with the following data:

```json
{
    "count":   z, 
    "time":    (RFC3339 time), 
    "node_id": UUID
}
```

A GET request to `http://.../poll` will also immediately return this information.

NODE_ID should also be set