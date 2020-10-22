The Query and Execute initiator is meant to query an on-chain contract function, and execute a job with the returned data. If the returned value is an array, it will execute a job run for each element in the array.

## Type handling

### Boolean

If the solidity function returns a boolean value, the QAE initiator will only initiate a job run if the returned value is `true`.

A return value of `false` is a no-op.

### Array of addresses

If the solidity function returns an array of addresses, the QAE initiator will initiate a job run for each address.

The address is provided in the job run as the defined response key (default: "value").

If the array is empty, no job runs will be initiated.
