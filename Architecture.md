* https://github.com/polkadot-js/apps
  * @polkadot/ui-app | packages/ui-app/index
    * provides `createApp` to wrap `App` component of packages/apps, providing:
      * @polkadot/api-provider (from https://github.com/polkadot-js/api)
        * utility functions for HTTP or WS provider interaction (i.e. connection status, on event emitted listener, send queue with JSON encoding, subscribe, unsubscribe)

      * @polkadot/api-rx (from https://github.com/polkadot-js/api)
        * provides wrapper with RxJs (https://github.com/ReactiveX/RxJS)
          * types used from @polkadot/jsonrpc include:
            * `Interfaces` type (i.e. author, chain, state, system) for submitting an extrinsic/transaction or querying the system or storage of the Polkadot Node https://github.com/paritytech/polkadot via WS
            * `BehaviorSubject` is used for the connection status http://reactivex.io/rxjs/manual/overview.html#behaviorsubject
          * observable subscriptions are made to the subjects/methods (i.e. staking > stake()) in API sections (i.e. extrinsic sections or query storage area sections) to update the UI in response to transactions/queries send via JSONRPC to the Polkadot Node, which are cached using @polkadot/api-rx/observable

      * passes down Props including CSS styles (semantic-ui-css is used https://semantic-ui.com/), Internationalisation (react-i18next)

  * @polkadot/apps | packages/apps/src/index.ts
    * `App` component includes:
      * `Connecting` component is wrapped with `withApi` from `@polkadot/ui-react-rx/with/api`, for connection to the Polkadot Node
      * `Content` component for rendering the appropriate package depending on the browser url the user has navigated to
    * Webpack configuration is used to transpile TypeScript (TS) and Babel ES6 into JS, with source maps for debugging, and support for Internationalisation, BN.js (big numbers), Lodash
    * Shared React Components (used across different packages) and shared types declarations from libraries that do not support TypeScript (i.e. file-saver, react-file-reader)
    * Note: tsconfig.json in the root is used to map Polkadot packages written in TypeScript to their transpiled location in node_modules

  * @polkadot/app-accounts | packages/app-accounts
    
    * `keyring` loaded from '@polkadot/ui-keyring/index' into Creator.tsx (i.e. Create Account) and Editor.tsx (i.e. Edit Account) components providing a wrapper for the UI to interact with the Keyring stored in memory that uses @polkadot/util-keyring | https://github.com/polkadot-js/common/tree/master/packages/util-keyring
    * `KeyringPair` type loaded from @polkadot/util-keyring/types
    * Internationalisation (i18n) used to translate all strings
    * Example:
      * As a user going to https://poc-2.polkadot.io/#/accounts and clicking "Create Account" button, it causes packages/app-accounts/src/index.tsx to load packages/app-accounts/src/Creator.tsx via the `Component` component and passes down the prop `onBack` (which is used to automatically switch back to the "Edit Account" tab view after the user creates an account)
      * The "Create Account" component generates a `seed` using `randomBytes()` from '@polkadot/util-crypto/random/asU8a' and converts it to Hex, then generates the Polkadot Address by passing the generated seed to `addressFromSeed(seedAsHex)`, which first formats the seed by converting it from Hex to Uint8Array, and then passes it to `keypairFromSeed(formattedSeed)` from '@polkadot/util-crypto/nacl/keypair/fromSeed', and then we call the `publicKey()` method of KeyringPair type from @polkadot/util-keyring/types.d.ts (implemented in @polkadot/util-keyring/pair/index.ts) and pass that value as a argument to `addressEncode(keyringPairPublicKey)` from '@polkadot/util-keyring/address/encode', which encodes the public key into a Polkadot Address (i.e. 5xxx) by prepending a prefix, running the Blake2 (https://blake2.net)cryptographic hash function over it, and encoding it with Base58 (bs58 npm package)
      * When the user enters a password and clicks "Save" to create the account, it calls `onCommit`, which calls `keyring.createAccount(formattedSeed, password, name)`. `createAccount` is defined in packages/ui-keyring/src/index.ts, and calls `keyring.addFromSeed(seed, meta)`
        ```
        pairs.add(createPair(naclKeypairFromSeed(seed), meta)),
        ```
        which uses: naclKeypairFromSeed from '@polkadot/util-crypto/nacl/keypair/fromSeed', which returns an object containing a `publicKey` & `secretKey` generated from the supplied seed ... so the seed/secretKey is available in memory, not the encoded value

      * Both Creator.tsx "Create Account" and Editor.tsx "Edit Account" import `keyring` (i.e. '@polkadot/ui-keyring') which is used when the component generates its initial state loaded. If you open packages/ui-keyring/src/index.ts, you'll notice that when `keyring` is imported, it imports
      testKeyring from '@polkadot/util-keyring/testing', which generates assigns to the state property `keyring` the value of calling testKeyring(), which generates numerous test accounts (i.e. alice, bob, ferdie, ..., one, two), with isTestMode set to true for each. It then passes the `state` as an argument to `loadAll(state)`, which is a method of `KeyringInstance` type, which is defined in packages/ui-keyring/src/loadAll.ts. loadAll.ts iterates through each Key/Value pair in the browser's Local Storage to load any existing Polkadot accounts that the user has previously created. If it detects a Key in Local Storage that is prefixed with `account:` or `address:` then it reads the Value from Local Storage. 
      Note that those with `address:` are generated from https://poc-2.polkadot.io/#/addresses, but we are just interested in those from https://poc-2.polkadot.io/#/accounts for the purposes of this explanation. 
      Using the Value from Local Storage, it runs:
        ```
        keyring.addFromJson(json as KeyringPair$Json);
        available.account[json.address] = json;
        ...
        createOptions(state);
        ```
      Where `keyring.addFromJson` calls `addFromAddress` from util-keyring behind the scenes in @polkadot/util-keyring/index.ts, which runs `pairs.add(createPair({ publicKey: addressDecode(address) }, meta, defaultEncoded));`.
      Here the encoded value is available, but the seed/secretKey is not since the secretKey would have to be passed as a property of the first parameter like when the account is created and NACL returns an object with both publicKey and secretKey and stores in memory (at least not until unlocked)
      . It decodes the address using bs58 and blake2b to regenerate the publicKey, runs `createPair` that re-encodes the publicKey to an address and creates a pair object with various methods (i.e. `.decodePkcs8`, `.isLocked`, etc) and updates a map of indexed KeyringPairMap.
      Then `available.account[json.address] = json;` updates the state stored in the wrapper @polkadot/ui-keyring (i.e. state.available.account['5xxx'] = {"address":"",...}).
      And the `createOptions(state)` resets the `options` property of `state` (i.e. `state.options`) whose value is an object with attributes such as `accounts` of type Array.
      It updates `state.available.account[address]` with an object containing information from the util-keyring memory if it exists, and updates state.options.account and state.options.testing each with an array of accounts that have `isTesting` set to true or false. 