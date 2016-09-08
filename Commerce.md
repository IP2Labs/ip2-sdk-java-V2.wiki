To execute a commerce request, do the following.
## Create IP2Gateway
```IP2Gateway gateway = new IP2Gateway(Environment.SANDBOX, userkey, password, subscriptionId, accountId);``

## Get products
```gateway.getProducts(offset, count);```