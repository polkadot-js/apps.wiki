* Debugging with JSON RPC calls from Polkadot-JS Apps to Polkadot Client Node
  * Prerequisites: Start [Polkadot Client Node](https://github.com/paritytech/polkadot), then start [Polkadot-JS Apps](https://github.com/polkadot-js/apps). 
  * Go to http://localhost:3000/#/ (Explorer tab) in Google Chrome browser. 
  * Open Google Chrome Developer Tools window (View > Developer > Developer Tools). 
  * Click the Network tab in the Developer Tools window. 
  * Refresh the webpage (View > Reload this webpage) and a list of network requests and associated status codes should be shown. 
  * Click Network Name "127.0.0.01" after scrolling down the list to find it (it corresponds to the Websocket GET requests to ws://127.0.0.1:9944, as shown in the Headers tab), or just filter it by clicking the "WS" button. 
  * Click the "Frames" tab to view JSON RPC calls. 
  * Click a row in the "Data" column (JSON RPC Data) to view the content associated with it (if you cannot see any rows then find the horizontal separator and drag it down)

* JSON RPC Data shown in the "Explorer" tab may include:
```
{id: 5, jsonrpc: "2.0", method: "subscribe_newHead", params: []}
{jsonrpc: "2.0", result: "Development", id: 2}
{jsonrpc: "2.0", result: "parity-polkadot", id: 3}
{jsonrpc: "2.0", result: "0.2.0", id: 4}
{jsonrpc: "2.0", method: "chain_newHead", params: {result: {digest: {logs: []}, extrinsicsRoot: "0x123", number: 123, parentHash: "0x012", stateRoot: "0x001"}, subscription: 0}}
```
  * Notes:
    * `subscribe_newHead` calls the Polkadot Client Node blockchain API's [`subscribe_new_head`](https://github.com/paritytech/polkadot/blob/master/substrate/rpc/src/chain/mod.rs#L55) function to subscribe to getting the hash of the header of a relay chain block, and `chain_newHead` is a call to get the hash of that header.

* JSON RPC Data shown in the "Accounts" tab may include:
  * Note: Below is an example of a query from the UI with an Account ID that does not exist in the Polkadot Client Node
```
{id: 6, jsonrpc: "2.0", method: "state_getStorage", params: ["0x123"]}
{jsonrpc: "2.0", error: {code: -32603, message: "Unknown error occured", data: "Error(Client(NoValueForKey([0, 37, ..., 4, 61])), State { next_error: None, backtrace: InternalBacktrace { backtrace: None } })"}, id: 6}
```

* JSON RPC Data shown in the "Storage" tab may include:
  * Note: Response data from the Polkadot Client Node are provided in the value of the `results` key, as shown:
```
{id: 6, jsonrpc: "2.0", method: "state_getStorage", params: ["0x123"]}
{jsonrpc: "2.0", result: "0x123", id: 135}
```

* JSON RPC Data shown in the "Extrinsic" tab may include:
  * Example: Select Account "ALICE", Select from extrinsic section "staking", Select submit the following extrinsic "stake()", with an index of "0", Click "Submit Transaction". Confirmation modal displays: 
`You are about to sign a message from 5GoKvZWG5ZPYL1WUovuHW3zJBWBP5eT8CbqjdRY4Q6iMaDtZ calling staking.stake with an index of 0. The encoded parameters contains the data 0x0201`. Clicking "Sign and Submit" should then display a toaster message `author.submitExtrinsic sent`. JSON RPC request and response are shown as:
```
{id: 274, jsonrpc: "2.0", method: "author_submitExtrinsic", params: [{0: "0x123456"}]}
{jsonrpc: "2.0", result: "0x789", id: 274}
```
    * Note: If you then navigate to the "RPC" tab, the result of the query will be shown