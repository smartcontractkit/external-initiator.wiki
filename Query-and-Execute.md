The Query and Execute initiator is meant to query an on-chain contract function, and execute a job with the returned data. If the returned value is an array, it will execute a job run for each element in the array.

## Type handling

### Boolean

If the solidity function returns a boolean value, the QAE initiator will only initiate a job run if the returned value is `true`.

A return value of `false` is a no-op.

#### Example

```javascript
// Node polls this function
function canExecute() public view returns (bool) {
  return someFlag;
}

// If canExecute() returns true, node triggers a job
// run which can call this function
function execute() external {
  require(canExecute(), "Cannot execute");
  someFlag = false;
}
```

### Array of addresses

If the solidity function returns an array of addresses, the QAE initiator will initiate a job run for each address.

The address is provided in the job run as the defined response key (default: "value").

If the array is empty, no job runs will be initiated.

#### Example

```javascript
// Node polls this function for a list of addresses
function getDelinquentAddresses() public view returns (address[] memory) {
  uint256 count;
  for (uint i = 0; i < users.length; i++) {
    if (isDelinquent(users[i])) {
      count++;
    }
  }
  if (count == 0) {
    return new address[](0);
  }
  address[] memory delinquentAddresses = new address[](count);
  for (uint i = 0; i < users.length; i++) {
    if (isDelinquent(users[i])) {
      delinquentAddresses[i] = users[i];
    }
  }
  return delinquentAddresses;
}

// If getDelinquentAddresses() returns any addresses, node triggers a job
// run which can call this function for each address returned
function execute(address _user) external {
  require(isDelinquent(_user), "Not delinquent");
  _execute(_user);
}
```

## Configuration

The QAE endpoints can be configured with the following formats:

- HTTP(s) RPC: `{"name":"name-here","type":"eth-query-and-execute","url":"http://endpoint/","refreshInterval":600}`
- WS(S): `{"name":"name-here","type":"eth-query-and-execute","url":"ws://endpoint/"}`

`refreshInterval` is number of seconds to wait between polling the endpoint.

WS connections will poll on every new head.