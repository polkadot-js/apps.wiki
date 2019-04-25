### Build latest Substrate master

* Ask an owner/maintainer of https://github.com/paritytech/substrate what branch includes the breaking changes that are to be merged into the master branch

In Substrate repo:
* Fetch that branch i.e. `git fetch origin v1:v1 && git checkout v1`
* Build Substrate, purge the chain and run Substrate `scripts/build.sh && cargo build && cargo run -- purge-chain --dev && cargo run --release -- --dev

### Import changes from Polkadot-JS API into Polkadot-JS Apps

In Polkadot-JS API repo: 
* Fetch the branch that incorporates Substrate metadata changes (i.e. `git fetch origin am-blake2:am-blake2 && git checkout am-blake2`). Example: https://github.com/polkadot-js/api/pull/857
* Manually copy over folders in api/packages over to polkadot-js/apps/node_modules/@polkadot/api/packages

* Use Lerna (instead of Yarn) to install dependencies and run Polkadot JS-Apps with `lerna bootstrap` (since we want to use the local dependencies in the packages folder instead of fetching them from NPM)


so lerna uses the local dependencies in the packages folder instead of npm

$apps yarn run start


That way you even further edit the api packages in typescript, you just need to copy them back to the original api repo afterwards
luke
i'm assuming you were working in the v1.0 branch of substrate?