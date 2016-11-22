## Table of Contents
1. [Application](#application)
2. [Build process](#build-process)
3. [Requirements](#requirements)
4. [Scope](#scope)
5. [Release notes](#release-notes)
6. [Collaboration infrastructure](#collaboration-infrastructure)


## Application

Unfortunately, all functionality planned for this iteration was not completed, some functionality is needed to be pushed towards early 3rd iteration.

It was intended that our app would have architectural structure as shown on the following picture and described under [Technical solution](https://github.com/marinan87/smartsafe/wiki/Technological-solution)

![](https://cloud.githubusercontent.com/assets/22557661/19569264/c986ca7c-96fd-11e6-8dae-358454c08e69.jpg)

The component that is mainly lacking is GUI (called Node.js scripts on architectural document). 

At the moment, it is possible to use GUI to encrypt files and upload them to dropbox. It is not yet possible to send file metadata to Ethereum since our Ethereum API refuses to connect to any testnetwork when accessed through GUI. It’s also not yet possible to download and decrypt files through GUI. 

Also, uploading files has currently a major limitation that it’s only possible to upload files that have been previously moved to application folder (SmartSafeClient folder in user’s home directory, this is generated for the user when app starts).

RESTful web service, on the other hand, is mainly complete. So is file encryption and decryption functionality and Dropbox API. 

## Build process
The build and test lifecycle is presented here in the wiki:
* [Client](https://github.com/marinan87/smartsafe/wiki/Getting-started:-client)
* [Server](https://github.com/marinan87/smartsafe/wiki/Getting-started:-server)

The client and the server have both test tasks that are run by the committers. However, since the prototype has been changing rapidly, the test-coverage can be lacking (client-side), but more integration tasks will be added during the 3rd iteration to ensure the robustness of the final release.

## Requirements
All requirements are noted in our wiki:
* [Functional](https://github.com/marinan87/smartsafe/wiki/Requirements-(functional))
* [Non-Functional](https://github.com/marinan87/smartsafe/wiki/Requirements-(non-functional)). 

Preliminary UI prototype can be found [**here**](https://github.com/marinan87/smartsafe/wiki/UI-prototype). 

##Scope

As is the usual case, not everything went according to plan - some issues planned for 2nd iteration were postponed to 3rd iteration and some tasks were resolved faster than hoped for (mainly thanks to some functionality being present in the project this idea is forked from).

Unresolved tasks are dealt with case-by-case and prioritized accordingly while being agile - meaning priorities may change more than once.

For the final release, the main will have all components connected with most important functionality working. This means that the client is able to use the Electron client to upload, download & encrypt his connected Dropbox files with the side-effect of saving the file metadata unto Ethereum blockchain. The client will have the functionality of seeing his files being verified live to ensure that those have not been tampered with. Also, alongside adding & deleting Dropbox files, there will be an option to share (encrypted) files with client’s contacts securely.

Our web service provides the contacts for the client and from there he will have the chance of choosing one or multiple contacts to share the file with. The recipients can verify the file’s integrity and authenticity.

However, since public Ethereum blockchain costs real money, the final release will be using a private chain, but this is a minor concern - all private chains are are essentially chains just with limited user access and with zero usage fees.

## Release notes
Release notes can be found here: [Release notes](https://github.com/marinan87/smartsafe/wiki/Release-notes)

## Collaboration infrastructure