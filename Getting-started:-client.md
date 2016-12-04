This page will do it's best to help you get our application up and running.

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Install](#2-install-application)
3. [Test environment setup for developers](#3-testing-env-setup-for-developers-linux-is-the-best-choice-here)
4. [Geth setup for Linux](#4-geth-setup-linux)
5. [Geth setup for Windows](#5-geth-setup-windows)
6. [Running the app](#6-run-app)
7. [Tests](#7-tests)
8. [Troubleshooting](#8-troubleshooting)


## 1. Prerequisites

In order to run this app, you need Node 6.9 >= and npm. Instructions for it: http://blog.teamtreehouse.com/install-node-js-npm-windows (if you're a Linux user, we trust you're smart enough to know how to do it yourself)

## 2. Install application

    cd smartsafe/client
    npm install

This will install, update and build all required dependencies for electron app. 
Blockchain still needs to be installed and set up separately, see chapters [4. Geth setup for Linux](#4-geth-setup-linux) and [5. Geth setup for Windows](#5-geth-setup-windows)


**Things to note:**

* There are some dependencies, which uses `node-gyp` to build themselves. If you run into errors during initial `npm install`, try to install `node-gyp` following instructions [**here**](https://github.com/nodejs/node-gyp).
   
    _In Windows environment with VS Update 3 installed `npm` might be pointing to wrong version of `node-gyp`, see SO answer at https://stackoverflow.com/questions/38149603/npm-install-fails-with-error-c2373-with-vs2015-update-3_

    _If you get errors like `EACCES: Permission denied` when running `npm install`, specifically about installing `scrypt`, try to run it with `--unsafe-perm` flag. [See reasons here.](https://github.com/nodejs/node-gyp/issues/454#issuecomment-134140378)_

    _Another possible reason: some file/folder in node_modules has owner screwed up. Run `sudo chown {user}:{group} . -R` to reclaim ownership. **There are times when you do not want to change ownership** of the default directory that npm uses (i.e. /usr)_ https://docs.npmjs.com/getting-started/fixing-npm-permissions

* If `npm install` fails because of `node-gyp` issues, fix them first. Then remove all installed node modules and try again. It's necessary to remove all modules because some of them may have installed correctly but failed to run postinstall scripts because of `node-gyp` errors.

         rm -rf ./node_modules && npm install


## 3. Testing env setup for developers (Linux is the best choice here)

**This section is for developers, normal users don't need this**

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

## 4. Geth setup (Linux)

### Install Geth 

Follow the instructions here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

### Run Geth

#### Private chain
The instructions for setting up the chain's configuration: https://billmarino2.github.io/general/2015/12/09/JURIX-2015-setting-up-an-ethereum-testnet.html

**Get the config from client/chain/**

Start geth console (**if it starts generating DAG, it is a good idea to let it end that process before continuing**). The password is "pwd"

    geth --unlock=0 --datadir ./chain/testnet --ipcpath geth.ipc --nodiscover --networkid 45678 --port 30310 --rpc --rpcaddr "localhost" --rpcport 8110 --rpcapi "db,eth,net,web3" --rpccorsdomain="localhost" --maxpeers 0 --verbosity 6 --pprof --pprofport 6110 console

Start mining (this is a resource hog, so run it seconds before you run the client in chapter 4) and **skip to [chapter 6](#run-app)** 

    // starting miner
    miner.start(8);
    // sleep for 10 blocks.
    admin.sleepBlocks(10);
    // then stop mining (just not to burn heat in vain)
    miner.stop();

#### Private chain -- developer only

> "init ./chain/testnet/TestGenesis.json" is only required the first time the chain is started.

geth --datadir ./chain/testnet init ./chain/testnet/CustomGenesis.json

> It is recommended practice that for **testing** you use an alternative data directory and ports so that you never even accidentally clash with your live running node

> Don't use --dev, as it is being depracated.

If you have a geth node running, you can attach another geth instance to it using: `geth attach ipc:/{Ethereum_datadir_path}/geth.ipc`
 
    geth attach ipc:./chain/testnet/geth.ipc

Now you’ll need to initialize a new account on the testnet, and set it as your etherbase (the address that will receive mining rewards). In the javascript console type:
 
    personal.newAccount("password")

Now we’ll set it as the etherbase:  

    miner.setEtherbase(personal.listAccounts[0])

#### Public ($$$) TODO!

## 5. Geth setup (Windows)
Read the instructions for Linux first.
Download geth.msi [here](https://ethereum.github.io/go-ethereum/downloads/). Place it in the `client/` directory.

Start off with running (**in the client dir, as an administrator. If it starts generating DAG, it is a good idea to let it end that process before continuing**)

This opens the geth console and create a new account and assign it to etherbase (like in previous section).
Now you can start geth from (**you'll need to enter the password "pwd" for unlocking the account**)

    .\start-geth.bat

Then cd into C:\Users\...\smartsafe\client\chain\testnet (... being unique to each user) and run
    geth.exe attach

It should say "Welcome to the Geth JavaScript console!"

Now, start the miner by typing following command into Geth JS console (this is a resource hog, so run it seconds before you run the client) 

    miner.start()

To stop it, run

    miner.stop()

## 6. Run app
Make sure to run the chain node first. To run Electron app:

    npm run-script electron

#### Run client -- developer only

#### Linux

    ./client.sh     # run client

#### Windows

    npm start       # run client

## 7. Tests
Run

    npm test

## 8. Troubleshooting

Error: Cannot find module '../dropbox-auth.json' -- email one of us for it or create a Dropbox developer app (example of what the file should look like is in the client directory).

Missing ./chain/solc.exe -- email one of us for it