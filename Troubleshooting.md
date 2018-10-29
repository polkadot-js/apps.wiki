* **Problem**
  * Test Accounts not appearing in the UI
  * **Solution**
    * Test Accounts (i.e. Alice, Bob, etc) with 1.152E test DOTs should be working in the current "next" branch of polkadot-js/apps. Locally run paritytech/substrate using their "master" branch. Then locally run polkadot-js/apps using the "next" branch. Go to http://localhost:3000 in your web browser and go to the "Settings" menu tab http://localhost:3000/#/settings and change the value of "remote node/endpoint to connect to" to be "Local Node (127.0.0.1:9944)". The browser should refresh. Now go to the "Extrinsics" menu tab http://localhost:3000/#/extrinsics and the "using the selected account" drop-down selection box should contain the Test Accounts 
Unfortunately at the moment (29 October 2018) you will encounter errors such as `ERROR: Unimplemented type '::Type' requested. No renderer exists` because new Compacts encoding recently introduced into paritytech/substrate are breaking the metadata parsing in the front-end (such as BlockNumber, Balance, Nonce). The following PR is to resolve the matter in the API https://github.com/polkadot-js/api/pull/358, however further changes to Apps will still be required.
* **Problem**
  * Database corruption errors encountered when trying to start a [Substrate Node](https://github.com/paritytech/substrate)
    * Example
```
$ ./target/debug/substrate --dev
2018-10-29 08:43:25 Substrate Node
2018-10-29 08:43:25   version 0.1.0-5c693b36-x86_64-macos
2018-10-29 08:43:25   by Parity Technologies, 2017, 2018
2018-10-29 08:43:25 Chain specification: Development
2018-10-29 08:43:25 Node name: best-doctor-1381
2018-10-29 08:43:25 Roles: FULL
2018-10-29 08:43:26 Initialising Genesis block/state (state: 0xd9db…b413, header-hash: 0x1b3c…09c2)
Error: UnknownBlock: Unknown block Hash(0x32ac989faa43a633ff8b61ec1f22644448fa5eac96acd3400599c3b95b6b4742)
```
*
  *
    * **Solution** <a id="delete-database-files-substrate"></a>
      * Delete Substrate database files (i.e. in the db folder) for the chain (i.e. development, krummelanke, etc) you are trying to use:
```
substrate purge-chain --help
```

*
  *
    *
      * Alternative
```
rm -rf ~/Library/Application\ Support/Substrate/chains/development/db
```
  * Database corruption errors encountered when trying to start a [Polkadot Client Node](https://github.com/paritytech/polkadot)
    * Example
      * `DB corrupted: Invalid argument: You have to open all column families. Column families not opened: col3, col4, col5, col0, col1, col6, attempting repair Error: Backend error: Received null column family handle from DB.`
    * **Solution** <a id="delete-database-files"></a>
      * Delete Polkadot database files (i.e. in the db folder) for the chain (i.e. development, krummelanke, etc) you are trying to use:
        * If using macOS and using Development chain specification `./target/debug/polkadot --chain=dev` (where only a single node is required to generate blocks) then just delete the contents of /Users/Me/Library/Application Support/Polkadot/chains/development/db, then restart the Polkadot Client Node
        * If when starting the Polkadot Client you were passing the `-d` or `--base-path` option with a custom location (i.e. `-d /tmp/alice`) to store the database files, then delete the contents of that directory (i.e. `rm -rf /tmp/alice*/ && rm -rf /tmp/bob*/`)
  * No new blocks being generated
    * Example
      * If it repeatedly displays `Idle (0 peers), best: #500 (...)` but the value of `#500` does not increment to `#501`
    * **Solution**
      * If you're using Local chain specification `./target/debug/polkadot --chain=local --validator --key Alice -d /tmp/alice`, then ensure you're running a second node too. See [Local Two-node Testnet](https://github.com/paritytech/polkadot#2-local-two-node-testnet)
      * [Delete Polkadot database files](#delete-database-files)
  * Unable to connect to the remote PoC-2 Polkadot Client Node using Websockets connection when passing the WS_URL parameter when launching the Polkadot-JS Apps entry point with `WS_URL=wss://poc-2.polkadot.io:9944 yarn run start` and trying to access the application at http://localhost:3000
    * **Solution**
      * If you're using macOS try killing webpack-serve with `killall webpack-serve`, and then restart
  * Unknown errors appearing on Polkadot Client Node after starting Polkadot-JS Apps
    * Example: 
      * `Unknown error: Error(Client(NoValueForKey([94, 75, ..., 10, 128])), State { next_error: None, backtrace: InternalBacktrace { backtrace: None } })` appears in Polkadot Client Node terminal logs each time you click the Extrinsics or Accounts tabs in the Polkadot-JS Apps (polkadot-js/apps) UI at localhost:3000
    * **Solution**
      * Value of User Account is not found to exist as an entry corresponding to the Key of balance or accountIndex in the state of the Polkadot Client Node when the Polkadot-JS Apps UI queries the state.
  * After creating a Proposal(s) with Polkadot-JS Apps (i.e. http://localhost:3000/#/extrinsics Extrinsics tab > Select Account "ALICE", Select from extrinsic section "democracy", Select submit the following extrinsic "propose(proposal, value)", Select proposal: Proposal (section) of "consensus", Select proposal: Proposal (extrinsic) of "setCode(code)", Drag-and-drop into code: Code section a file containing some text, Enter value: Balance of at least "10", Click "Submit Transaction", Clicking "Sign and Submit" in confirmation modal window) and then querying the state of the Polkadot Client Node for the list of Proposals (i.e. http://localhost:3000/#/storage Storage tab > Select query storage area "democracy", Select with storage key "proposals()", Click "+" button) it returns `unknown`
    * **Solution**
      * Temporarily increase the voting period at [Line 332 of paritytech/polkadot/substrate/runtime/democracy/src/lib.rs](https://github.com/paritytech/polkadot/blob/master/substrate/runtime/democracy/src/lib.rs#L332) to `voting_period: T::BlockNumber::sa(1000000000000),` so that proposals do not expire before you query or vote on them
  * Missing dependency or unable to build
    * **Solution**
      * Kill all webpack-serve tasks in Activity Monitor `killall webpack-serve`
  * Broken pipe when building Docker container that downloads and compiles Polkadot
```
docker-compose up --force-recreate --build;

Cloning into 'polkadot'...
v0.2.3
From https://github.com/paritytech/polkadot
 * [new tag]         v0.2.3     -> v0.2.3
warning: refname 'v0.2.3' is ambiguous.
Switched to branch 'v0.2.3'
...
*** Building wasm binaries in polkadot/parachain/test-chains/basic_add
...
Downloading bitflags v0.7.0
...
   Compiling multiaddr v0.3.0 (https://github.com/tomaka/libp2p-rs?branch=polkadot-2#725f9f78)
packet_write_wait: Connection to 175.104.142.182 port 22: Broken pipe
```
*
  *
    * **Solution**
      * Create and ~/.ssh/config file (i.e. `touch ~/.ssh/config`) with the following contents
```
Host *
  ServerAliveInterval 30
  ServerAliveCountMax 5
```