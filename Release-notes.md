* **0.0.2**
 * Functionality
    * App is able to authenticate itself with Dropbox.
    * App is able to create a connection to Ethereum network if it has been started before launching app.
    * Application runs on local private chain.
    * It is possible to upload files to Dropbox through GUI.
    * File is automatically encrypted before upload.
    * It is possible to delete files from Dropbox.
    * User registration, logging in and obtaining public key of a user is implemented in REST service.
 * Known bugs
    * App doesn't connect to blockchain network if it was started before launching app.
    * When file upload completes, cloud upload button should turn into green checkmark.
    * Dropbox authentication opens in browser window (it would be more user-friendly if it opened inside app as a modal or popup).
 * Unimplemented functionality
    * User registration in GUI.
    * Visual indication of file upload progress.
    * Option to choose whether to encrypt a file or not.
    * Sharing between users.
    * Decrypting files through GUI (functionality exists, GUI part is not done yet).
    * Storing link to shared file in REST service.
    * Sending file hash to blockchain after file upload.

* **0.1.0**
 * Added features
    * Decrypting file on download.
    * Opening downloaded and decrypted file through app.
    * Now user sees messages about what is going on in the app (via status messages on bottom bar)
    * Saving file hash and metadata to blockchain
    * Showing file status in file list (by comparing file hash with the one saved on the chain)
 * Bug fixes
    * Showing message to user if he tries to upload a file that is already in his Dropbox.
    * Showing visual indication if file upload is complete.
    

* **0.1.1**
 * Bug fixes
    * Downloaded file is now written fully to disc before being decrypted.
    * Hash comparison takes into account that file may have been removed from dropbox.
