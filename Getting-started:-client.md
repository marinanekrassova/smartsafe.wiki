## Install 

    cd smartsafe/client
    npm install
    npm install browserify -g

There is dependency `scrypt`, which uses `node-gyp` to build itself. If you run into errors during initial `npm install`, try to install `node-gyp` following instructions [here](https://github.com/nodejs/node-gyp).

_In Windows environment with VS Update 3 installed `npm` might be pointing to wrong version of `node-gyp`, see SO answer at https://stackoverflow.com/questions/38149603/npm-install-fails-with-error-c2373-with-vs2015-update-3_

_If you get errors like `EACCES: Permission denied` when running `npm install`, specifically about installing `scrypt`, try to run it with `--unsafe-perm` flag. [See reasons here.](https://github.com/nodejs/node-gyp/issues/454#issuecomment-134140378)_

_Another possible reason: some file/folder in node_modules has owner screwed up. Run `sudo chown {user}:{group} . -R` to reclaim ownership. **There are times when you do not want to change ownership** of the default directory that npm uses (i.e. /usr)_ https://docs.npmjs.com/getting-started/fixing-npm-permissions

## 1. Testing env setup (Linux is the best choice here)
### Install testrpc & truffle
Testrpc is a faster testing alternative to geth. For testrpc you’ll need Python and pip.

    npm install -g ethereumjs-testrpc
    apt get solc # for truffle
    npm install -g truffle

_If you run into issues with secp256k1, check that you have all requirements installed: https://github.com/cryptocoinjs/secp256k1-node/tree/15e14632eabfa54248af97f3ff7a9dcf96f67271#windows_

#### Optional (linter for .sol files)

    npm install -g solium

### Run testrpc

    ./testrpc.sh

### Running the app with testrpc
Everytime you restart testrpc, you need to re-deploy the contracts to the chain. For this, run:
    truffle migrate
Note that Testrpc will also forget about any data loaded up to the chain, when you stop it.

After that you can run the client.
    ./client.sh

## 2. Geth setup (Linux)

### Install Geth 

Follow the instructions here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

### Run Geth

#### Private chain
Start geth console and log to gethLog 

> It is recommended practice that for **testing** you use an alternative data directory and ports so that you never even accidentally clash with your live running node

    geth --dev --ipcpath ~/Library/Ethereum/geth.ipc --nodiscover --networkid 4567890 --port 30310  --rpcport 8110 --rpcapi "web3" --rpccorsdomain="*" --genesis ~/Ethereum/TestGenesis.json --mine --unlock=0 1 --verbosity 6 --pprof --pprofport 6110 init ~/Ethereum/TestGenesis.json console 2>> gethLog

> --dev does the following things to make development easy (source):
    Sets --vmdebug (Virtual Machine debug output)  
    Sets --maxpeers 0 (Networking disabled)  
    Sets --gasprice 0 (Make your contracts affordable)  
    Sets --port 0 (Listen on a random port)  
    Sets --shh (Whisper protocol enabled)  
    Sets --datadir to a temporary directory on your hard drive  
    Enables "dev mode", which causes geth to automatically generate a new genesis block the first time you run it.  
http://ethereum.stackexchange.com/questions/125/how-do-i-set-up-a-private-ethereum-network  

If you have a geth node running, you can attach another geth instance to it using:
    geth attach

Now you’ll need to initialize a new account on the testnest, and set it as your etherbase (the address that will receive mining rewards). In the javascript console type:
    personal.newAccount("password")

Now we’ll set it as the etherbase:
    miner.setEtherbase(personal.listAccounts[0])

Start mining
    // starting miner
    miner.start(8);
    // sleep for 10 blocks.
    admin.sleepBlocks(10);
    // then stop mining (just not to burn heat in vain)


#### Public ($$$) TODO!
    geth --datadir ~/Ethereum/datadir --maxpeers 0

## 3. Geth setup (Windows)

### Install Geth 

Follow the instructions here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

### Run Geth
#### Private chain
#### Public ($$$) TODO!

## Run app client and server

Make sure to run the chain node first.

#### Linux

    ./client.sh     # run client

#### Windows

    npm start       # run client
