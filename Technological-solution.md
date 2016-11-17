## A few words on technology used

What technological approaches do we intend to use to solve the problem?

* Running Ethereum’s Go Client to act as a node on the Ethereum blockchain network
* Standalone Android/NodeJS app that optionally encrypts and decrypts files, interacts
with the Ethereum client and Dropbox API
* RESTful web service with clear API for third party developers

## High-level overview of system architecture
![component diagram](https://cloud.githubusercontent.com/assets/22557661/19569264/c986ca7c-96fd-11e6-8dae-358454c08e69.jpg)
For viewing the full size image, please click this <a href="https://cloud.githubusercontent.com/assets/22557661/19569264/c986ca7c-96fd-11e6-8dae-358454c08e69.jpg">link</a>.

## Documentation

All project-related UML diagrams will be collected into a single Visual Paradigm project file. The file can be found here: [Smartsafe.vpp](https://livettu.sharepoint.com/sites/safebox/Shared%20Documents/Smartsafe.vpp). Other project-related documentation is stored on [SharePoint](https://livettu.sharepoint.com/sites/safebox/Shared%20Documents/Forms/AllItems.aspx), except RESTful service API specification which is stored [here](https://documenter.getpostman.com/view/1161970/smartsafe-rest/2Mst2V).

## Sharing process mechanics

The biggest question is how to encrypt the file so that both author and addressee could decrypt it.

One of the possible solutions:
<p><i>As we decided earlier, each user will still have a pair of private/public key, which is generated on the first run of client app. The public keys of users are still to be stored in our server.</i>
<ol>
<li>Use symmetric key encryption (AES-256-CTR - parallel) to encrypt/decrypt the file itself. For each file to be uploaded to Dropbox, we shall generate this key randomly and encrypt the file with this key before uploading. 
<li>Encrypted file is uploaded to Dropbox, user receives unique link to the uploaded file. If user has a Dropbox directory then move the file there instead of the uploading through the app.
<li>A SHA256 hash of the encrypted file is calculated locally. Link and hash are combined into one string, encrypted with generated key from step 1 (to be discussed, probably it's not necessary), and pushed to Ethereum. Maybe this information should also contain the current system date/time (TBD).
<li>After that, this generated key itself is encrypted with file author's public key. The encrypted key, together with the author's user ID and path to Dropbox file, are uploaded to our server. A copy of this information will be stored in file author's local storage (backup in case our REST service is unavailable).
<li>If the author wants to access their file, he or she downloads the file from Dropbox, obtains the encrypted key for that file from our server (or local copy), and decrypts the file <u>key</u> with the private user key. Then the decrypted key is used to decrypt the <u>file</u> itself.
<li>If the author wants to share this file with another user, he or she:
<ul>
<li>Obtains a public key of the addressee from our server (as in our initial scheme).
<li>Obtains an encrypted key for the file to be shared from our server and decrypts it with their private key.
<li>Encrypts this key again with the public key of addressee.
<li>Uploads the encrypted key, with addressee ID and link to Dropbox file, to our server. Addressee receives notification about incoming file.
<li>Addressee gets the link to file and encrypted key. 
<li>Addressee downloads the file from Dropbox. Addressee can calculate the hash of downloaded file, and verify that this pair of hash and link exists in blockchain (=file is unchanged).
<li>Addressee decrypts the file <u>key</u> with their private key, and then decrypts the file itself.
</ul>
</ol>
![sharing a link with another user](https://cloud.githubusercontent.com/assets/11898033/19360491/86a8b3da-9187-11e6-8610-15ea17b8cc89.jpg)

### ER model
The logical model that supports persisting of necessary entities according to the above described process looks as follows:
![entity relationship diagram](https://cloud.githubusercontent.com/assets/22557661/19662603/e5efd53c-9a40-11e6-9ed8-cde9dc4bfa7e.jpg)

## Papers and articles
These papers will give us information on how to best build a decentralized system that is both
secure and private. The first will be used to learn about this in the context of the Ethereum
blockchain network and Dropbox, while the other gives additional technical insights into
implementing our project.
* TUT MSc student’s thesis (in progress) supervised by Dr. Alexander H. Norta
* https://storj.io/metadisk.pdf

## List of development tools
* [Node.js](https://nodejs.org/)
* [Geth](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum)
* [npm](https://www.npmjs.com/)
* [Electron](http://electron.atom.io/)
* [React](https://facebook.github.io/react/)
* [Redux](http://redux.js.org/)
* [Mocha](https://mochajs.org/) - clientside testing
* [Istanbul](https://github.com/gotwarlost/istanbul) - clientside coverage
* [testrpc](https://github.com/ethereumjs/testrpc) 
* [truffle](https://github.com/consensys/truffle)
* [Eclipse Neon](http://www.eclipse.org/neon/) (+Spring Tools Suite, m2e, [m2e-apt](https://marketplace.eclipse.org/content/m2e-apt), EclEmma)
* [Lombok plugin](https://projectlombok.org/) for Eclipse
* [Mapstruct](http://mapstruct.org/)
* [Apache Tomcat 7](https://tomcat.apache.org/download-70.cgi)
* [Apache Maven 3](https://maven.apache.org/download.cgi)
* [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop)
* Git (hosted at [GitHub](https://github.com))
* [Visual Paradigm Community Edition](https://www.visual-paradigm.com/download/community.jsp) + [draw.io](www.draw.io)
* DBMS (see below)

## DBMS selection for prototype

The scope of the search for DBMS suitable to prepare a quick prototype was limited to only products distributed for free and supporting connectivity through JDBC. With the exception of HSQLDB and Derby, we only considered DBMS systems that are within the top 25 most popular according to [this](http://db-engines.com/en/ranking) ranking.  Based on these criteria, the following alternatives were considered:

| DBMS | Relational? | Embedded / lightweight? | ORM/Hibernate support | Relative ease of setup |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| MySQL  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png) | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png) |
| PostgreSQL  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png)  | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png) | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png) |
| SQLite  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png)  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) |
| **HSQLDB**  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png)  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) (supports both embedded and server modes) | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) (however, some incompatibilities with hbm2ddl were reported)  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) |
| Derby (JavaDB)  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png)  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) (supports both embedded and server modes) | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) |
| Neo4J  | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png)  | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) (supports both embedded and server modes) | N/A | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png) |
| Cassandra  | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png)  | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png) | N/A | ![yes](https://cloud.githubusercontent.com/assets/22557661/19650678/cb723fc0-9a12-11e6-80f0-2e4687977945.png)  |
| Redis  | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png)  | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png) (support for embedded mode discontinued) | N/A | ![no](https://cloud.githubusercontent.com/assets/22557661/19650680/ce6d9d50-9a12-11e6-9392-51edcc6f6563.png) |

After long consideration, the final choice was made for HSQLDB due to relative easiness of setup with Spring Boot and Hibernate, availability of the large number of tutorials as well as the built-in GUI tool for database management. Compared with SQLite, it has considerably better support for concurrency, and compared with Derby it seems to be more easy to migrate later from HSQLDB to DBMS that will be used in production. NoSQL alternatives were evaluated, but were abandoned in the end due to lack of experience with them and lack of time for learning. MySQL and PostgreSQL were discarded due to relative inconvenience of setup.