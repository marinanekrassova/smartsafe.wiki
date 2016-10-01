TODO: instructions on how to setup development environment

Clone repo

    git clone https://github.com/marinan87/safebox.git

    cd safebox
    npm install
    npm install solc -g
    cp dropbox-auth.json.example dropbox-auth.json

[Acquire your own Dropbox API key and secret](https://www.dropbox.com/developers/apps/create) (actually, we _should_ probably only use one key per app, instead of everyone creating their own? But for now it will suffice)
Replace placeholders in `dropbox-auth.json` with your credentials.

Install geth by following the instructions here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

Start geth in one console window:
    
    geth --dev --ipcpath safebox --rpc --solc /usr/local/bin/solcjs

Start geth console in another window: 
    
    geth --dev attach ipc:/tmp/ethereum_dev_mode/safebox

Mine some blocks (follow first comment: http://ethereum.stackexchange.com/questions/125/how-do-i-set-up-a-private-ethereum-network)


Run safebox client and server in separate console windows:
    
    run ./server.sh

    run ./client.sh
