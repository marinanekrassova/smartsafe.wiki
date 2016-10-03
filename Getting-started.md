TODO: instructions on how to setup development environment

Clone repo

    git clone https://github.com/marinan87/safebox.git

    cd safebox

`scrypt` uses `node-gyp` internally (somewhere, anyone interested can go and find the place). Therefore we also need to install ´node-gyp´. Instructions can be found [here](https://github.com/nodejs/node-gyp) 

    npm install
    npm install solc -g
    cp dropbox-auth.json.example dropbox-auth.json

[Acquire your own Dropbox API key and secret](https://www.dropbox.com/developers/apps/create) (actually, we _should_ probably only use one key per app, instead of everyone creating their own? But for now it will suffice)
Replace placeholders in `dropbox-auth.json` with your credentials.

Install geth by following the instructions here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

> It is recommended practice that for testing you use an alternative data directory and ports so that you never even accidentally clash with your live running node (assuming that runs using the defaults. Starting your geth with in VM debug mode with profiling and highest logging verbosity level is recommended:  
geth --datadir ~/dapps/testing/00/ --port 30310 --rpcport 8110 --networkid 4567890 --nodiscover --maxpeers 0 --vmdebug --verbosity 6 --pprof --pprofport 6110 console 2>> ~/dapp/testint/00/00.log  
http://ethdocs.org/en/latest/contracts-and-transactions/contracts.html#testing-contracts-and-transactions

Start geth in one console window:
    
    geth --dev --ipcpath safebox --rpc --solc /usr/local/bin/solcjs

Start geth console in another window: 
    
    geth --dev attach ipc:/tmp/ethereum_dev_mode/safebox

Mine some blocks (follow first comment: http://ethereum.stackexchange.com/questions/125/how-do-i-set-up-a-private-ethereum-network)


Run safebox client and server in separate console windows:
    
    run ./server.sh

    run ./client.sh
