* Before running the [Polkadot Client Node](https://github.com/paritytech/polkadot) code  [increasing the Voting Period](https://github.com/polkadot-js/apps/wiki/Troubleshooting). Build the modified node (i.e. `./build.sh; cargo build;`) and then run it (i.e. `./target/debug/polkadot --dev --telemetry-url ws://telemetry.polkadot.io:1024`)

* Create a Proposal (aka motion) from Charlie (Council Member)
  * Go to Extrinsics tab at: http://localhost:3000/#/extrinsics
  * Select for "Account": CHARLIE (associated test DOT balance is shown on the right)
  * Select for "Extrinsic Section": councilVoting
  * Select for "Submit the Following Extrinsic": propose(proposal)
  * Select for "Proposal Section": consensus
  * Select for "Proposal Extrinsic": setStorage(entries)
  * Drag-and-drop a small text file into the browser for: setCode(code)
  * Click "Submit Transaction"
  * Check that the toaster that appears says "author.submitExtrinsic sent"

* View all the Proposals
  * Go to Storage tab at: http://localhost:3000/#/storage
  * Select for "query storage area": democracy
  * Select for "with storage key": proposals()
  * Select for "Submit the Following Extrinsic": propose(proposal)
  * Click the blue coloured "+" icon
  * Watch for the list of Proposals (Block and associated Hash of the Proposal) to appear. If no Proposals exist or have expired it will return `empty`