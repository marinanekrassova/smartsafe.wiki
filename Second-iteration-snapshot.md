## Application

Unfortunately, all functionality planned for this iteration was not completed, some functionality is needed to be pushed towards early 3rd iteration.

It was intended that our app would have architectural structure as shown [here](https://github.com/marinan87/smartsafe/wiki/Technological-solution)

The component that is mainly lacking is GUI (called Node.js scripts on architectural document). 

At the moment, it is possible to use GUI to encrypt files and upload them to dropbox. It is not yet possible to send file metadata to Ethereum since our Ethereum API refuses to connect to any testnetwork when accessed through GUI. It’s also not yet possible to download and decrypt files through GUI. 

Also, uploading files has currently a major limitation that it’s only possible to upload files that have been previously moved to application folder (SmartSafeClient folder in user’s home directory, this is generated for the user when app starts).

RESTful web service, on the other hand, is mainly complete.

## Build process
The build and test lifecycle is presented here in the wiki, here and here. The client and the server have both test tasks that are run by the committers. However, since the prototype has been changing rapidly, the test-coverage can be lacking (client-side), but more integration tasks will be added during the 3rd iteration to ensure the robustness of the final release.

