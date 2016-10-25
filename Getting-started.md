Your first step is to clone the project repo:

    git clone https://github.com/marinan87/smartsafe.git

After that proceed to the following pages for further instructions on how to set up your development environment:

* [Client](https://github.com/marinan87/smartsafe/wiki/Getting-started:-client) 
* [Server](https://github.com/marinan87/smartsafe/wiki/Getting-started:-server)
* [Server - DB](https://github.com/marinan87/smartsafe/wiki/Getting-started:-server:-database)

TODO: automate this process (scripts? VM?) 

# Client

## Install 

    cd smartsafe/client
    npm install

There is dependency `scrypt`, which uses `node-gyp` to build itself. If you run into errors during initial `npm install`, try to install `node-gyp` following instructions [here](https://github.com/nodejs/node-gyp).

_In Windows environment with VS Update 3 installed `npm` might be pointing to wrong version of `node-gyp`, see SO answer at https://stackoverflow.com/questions/38149603/npm-install-fails-with-error-c2373-with-vs2015-update-3_

_If you get errors like `EACCES: Permission denied` when running `npm install`, specifically about installing `scrypt`, try to run it with `--unsafe-perm` flag. [See reasons here.](https://github.com/nodejs/node-gyp/issues/454#issuecomment-134140378)_

_Another possible reason: some file/folder in node_modules has owner screwed up. Run `sudo chown {user}:{group} . -R` to reclaim ownership. **There are times when you do not want to change ownership** of the default directory that npm uses (i.e. /usr)_ https://docs.npmjs.com/getting-started/fixing-npm-permissions

## Set up Dropbox config

    cp dropbox-auth.json.example dropbox-auth.json

[Acquire your own Dropbox API key and secret](https://www.dropbox.com/developers/apps/create)

## 1. Testing env setup (Linux only)
### Install testrpc & truffle
For testrpc you’ll need Python and pip.

    npm install -g ethereumjs-testrpc

#### Optional (for contract tests)

    apt get solc # for truffle
    npm install -g truffle
    npm install -g solium

### Run testrpc

    ./testrpc.sh

## 2. Geth setup

### Install Geth 

Follow the instructions here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

### Run Geth (TODO)

#### Testing node
Start geth console and log to gethLog 
 
    geth --dev --datadir ~/dapps/testing/00/ --port 30310 --rpcaddr="0.0.0.0" --rpccorsdomain="*" --mine --unlock=0 1 --rpcport 8110 --networkid 4567890 --nodiscover --maxpeers 0 --verbosity 6 --pprof --pprofport 6110 --solc ./node_modules/solc/solcjs console 2>> gethLog

> It is recommended practice that for **testing** you use an alternative data directory and ports so that you never even accidentally clash with your live running node

#### Live running node

    geth --ipcpath safebox --rpc --solc ./node_modules/solc/solcjs

### Mine some blocks 
First answer @ http://ethereum.stackexchange.com/questions/125/how-do-i-set-up-a-private-ethereum-network

## Run app client and server

#### Linux

    ./server.sh     # run server
    ./client.sh     # run client

#### Windows

    npm run-script startServer     # run server
    npm start                      # run client


# Server (REST)

## Preparations

_If you haven't yet installed JDK 8, please do it before executing the following steps. It is also assumed that you checked out project's Git repo._ 

### Maven
[Download](https://maven.apache.org/download.cgi) and [install](https://maven.apache.org/install.html) latest version of Maven.

### Eclipse 
Download latest version of Eclipse IDE for Java EE Developers ([Neon](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neon1a)) and unpack it to the folder of your choice (f.e. C:\eclipse).

Run eclipse.exe (located inside C:\eclipse) and point to the new workspace location (f.e. C:\smartsafe-rest\wks-trunk). Check "Use this as the default and do not ask again". Press OK.

Close the Welcome screen.

From the upper menu select Help - Eclipse Marketplace... Search for Spring Tool Suite plug-in. Install Spring Tool Suite (STS) for Eclipse 3.8.2.RELEASE. On the Confirm Selected Features screen leave all the options selected. Accept the agreement and wait until installation completion. Restart the Eclipse. Close the STS welcome screen.


## Import projects

In the Project Explorer (left sidebar) right-click anywhere and choose Import - Import...

![](https://cloud.githubusercontent.com/assets/22557661/19594683/df1fb3c6-978e-11e6-8468-5373673eacbd.png)

Choose Maven -> Existing Maven Projects

![](https://cloud.githubusercontent.com/assets/22557661/19595592/4d06c0f6-9793-11e6-88e6-2bd9b6bc5d73.png)

Press Browse... and navigate to the server folder inside local project's Git repo. You should see something similar:

![mavenprojects2](https://cloud.githubusercontent.com/assets/22557661/19595689/bcc7d8da-9793-11e6-9f8c-55f96b2b17d1.png)

Uncheck the root pom.xml:

![mavenprojects3](https://cloud.githubusercontent.com/assets/22557661/19595837/6dbab2b6-9794-11e6-9b76-2fed978825cd.png)

Press Finish and wait until import completion. In the right lower corner you may observe the progress of Building workspace operation.

Add Problems view to the current perspective: Window - Show View - Other... - Problems. Make sure that projects have been compiled without errors.  

## Run test application

Press Ctrl + Shift + T to view Open Type dialog. Type "Appication" and select the one that resides in the 'helloworld' package.

![application](https://cloud.githubusercontent.com/assets/22557661/19596008/2e1bd4ea-9795-11e6-950e-9e84b2ea594a.png)

In the opened Application.java source code editor, right click anywhere and choose Run As - Spring Boot App.
If everything went correctly, you should see in Console output the following lines:

    2016-10-21 14:49:27.874  INFO 8180 --- [           main] s.b.c.e.t.TomcatEmbeddedServletContainer : Tomcat started on port(s): 8080 (http)
    2016-10-21 14:49:27.878  INFO 8180 --- [           main] helloworld.Application                   : Started Application in 2.413 seconds (JVM running for 2.823)

Open your browser and navigate to this [page](http://localhost:8080/greeting?name=User). Check that the output is:

    {"id":1,"content":"Hello, User!"}


# Database setup (REST)

For prototyping purposes we use HSQLDB as a DBMS. You don't need to install the DBMS separately, it is already provided via Maven dependencies for `smartsafe-rest-dao` module.

Here are described the steps you need to perform manually in order to import DB schema. The schema itself can be downloaded here.

## Start DBMS server

In the Project Explorer (left sidebar) expand the tree under `snartsafe-rest-dao` module. Expand Maven Dependencies. Right-click on the dependency hsqldb-1.8.0.10.jar and choose **Run As** - **Java application**.

![hsqldb_dependency_run](https://cloud.githubusercontent.com/assets/22557661/19680082/fe3801e8-9aac-11e6-9a9d-c83afadf10fb.png)

In the opened dialog, select **Server - org.hsqldb**.

![dbms_server](https://cloud.githubusercontent.com/assets/22557661/19680184/6335213e-9aad-11e6-8086-edba8f5cf681.png)
