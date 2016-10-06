TODO: instructions on how to setup development environment

# Clone repo

    git clone https://github.com/marinan87/smartsafe.git

# Client

## Install 

    cd smartsafe
    npm install

There is dependency `scrypt`, which uses `node-gyp` to build itself. If you run into errors during initial `npm install`, try to install `node-gyp` following instructions [here](https://github.com/nodejs/node-gyp).

_In Windows environment with VS Update 3 installed `npm` might be pointing to wrong version of `node-gyp`, see SO answer at https://stackoverflow.com/questions/38149603/npm-install-fails-with-error-c2373-with-vs2015-update-3_

_If you get errors like `EACCES: Permission denied` when running `npm install`, specifically about installing `scrypt`, try to run it with `--unsafe-perm` flag. [See reasons here.](https://github.com/nodejs/node-gyp/issues/454#issuecomment-134140378)_

_Another possible reason: some file/folder in node_modules has owner screwed up. Run `sudo chown {user}:{group} . -R` to reclaim ownership. There are times when you do not want to change ownership of the default directory that npm uses (i.e. /usr)_ https://docs.npmjs.com/getting-started/fixing-npm-permissions

## Set up Dropbox config

    cp dropbox-auth.json.example dropbox-auth.json

[Acquire your own Dropbox API key and secret](https://www.dropbox.com/developers/apps/create) (actually, we _should_ probably only use one key per app, instead of everyone creating their own? But for now it will suffice)
Replace placeholders in `dropbox-auth.json` with your credentials.

## 1 Testing env setup
### Install testrpc (client for testing) & truffle (smart contract testing)
For testrpc you’ll need Python and pip. For Truffle, solc:

    apt get solc

    npm install -g ethereumjs-testrpc
https://github.com/ethereumjs/testrpc

    npm install -g truffle
https://github.com/consensys/truffle

### Run things
    truffle init

Now start a client node in a new console window

    testrpc


## 2 Geth setup (don't scroll down from here until TBA)
### Install geth 

Follow the instructions here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

### Run things

Start geth in one console window:
    
    geth --dev --ipcpath safebox --rpc --solc ./node_modules/solc/solcjs


Start geth console in another window: 

* Windows

        geth --dev attach ipc:\\.\pipe\safebox

* Linux

        geth --dev attach ipc:/tmp/ethereum_dev_mode/safebox

> It is recommended practice that for **testing** you use an alternative data directory and ports so that you never even accidentally clash with your live running node (assuming that runs using the defaults. Starting your geth with in VM debug mode with profiling and highest logging verbosity level is recommended:  
geth --datadir ~/dapps/testing/00/ --port 30310 --rpcport 8110 --networkid 4567890 --nodiscover --maxpeers 0 --vmdebug --verbosity 6 --pprof --pprofport 6110 console 2>> ~/dapp/testint/00/00.log  
http://ethdocs.org/en/latest/contracts-and-transactions/contracts.html#testing-contracts-and-transactions

Mine some blocks (follow first comment: http://ethereum.stackexchange.com/questions/125/how-do-i-set-up-a-private-ethereum-network)


-------- Haven't gotten things below this line to run yet ---------

Run safebox client and server in separate console windows:
    
#### Linux

    ./server.sh     # run server

    ./client.sh     # run client

#### Windows

    npm run-script startServer     # run server

    npm start                      # run client