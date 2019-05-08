### Build the latest Substrate master

* Ask an owner/maintainer of https://github.com/paritytech/substrate what branch includes the breaking changes that are to be merged into the master branch

In Substrate repo:
* Fetch that branch i.e. `git fetch origin v1:v1 && git checkout v1`
* Build Substrate, purge the chain and run Substrate
```
scripts/build.sh
cargo build
cargo run -- purge-chain --dev
cargo run --release -- --dev
```

### How serialisation and deserialisation of Substrate Metadata works...

* Metadata is returned as a hexadecimal value that has been serialized by the Substrate node in response to each JSON RPC request. On the Rust side, the codec types and primitive types are implemented via the [parity-codec](https://github.com/paritytech/parity-codec)
* Deserialize the response using the [types](https://github.com/polkadot-js/api/tree/master/packages/types) package in Polkadot-JS via the SCALE codec.

### Updating Polkadot-JS API with new Metadata version

* TODO

### Import changes from Polkadot-JS API into Polkadot-JS Apps

In Polkadot-JS API repo: 
* Fetch the branch that incorporates Substrate metadata changes. Example: https://github.com/polkadot-js/api/pull/857, i.e.
```
cd api;
git fetch origin the-branch-i-want:the-branch-i-want;
git checkout the-branch-i-want
yarn build
```
* Manually copy over folders that have been built in api/packages over to polkadot-js/apps/node_modules/@polkadot/api/packages, i.e.
```
cp -r ./packages/api/build/* ../apps/node_modules/@polkadot/api/
```

In Polkadot-JS Apps repo:
* Use Lerna (instead of Yarn) to install dependencies and run Polkadot JS-Apps (since we want to use the local dependencies in the packages folder instead of fetching them from NPM)
```
lerna bootstrap;
yarn run start
```
* Using this approach you may still make further edits to the Polkadot-JS API package dependencies using TypeScript in the Polkadot-JS Apps repository. Ensure that you copy relevant changes back to the original Polkadot-JS API repository afterwards.
