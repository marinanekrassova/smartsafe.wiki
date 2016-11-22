* **0.0.2**
 * Functionality
    * App is able to authenticate itself with Dropbox.
    * App is able to create a connection to Ethereum network if it has been started before launching app.
    * Application runs on local private chain.
    * It is possible to upload files to Dropbox through GUI.
    * File is automatically encrypted before upload.
    * After upload, file hash is pushed to blockchain network.
    * It is possible to delete files from Dropbox
    * User registration is implemented in REST service
 * Known bugs
    * App doesn't connect to blockchain network if it was started before launching app.
    * When file upload completes, cloud upload button should turn into green checkmark.
    * Dropbox authentication opens in browser window (it would be more user-friendly if it opened inside app as a modal or popup)
 * Unimplemented functionality
    * User registration in GUI
    * Visual indication of file upload progress.
    * Option to choose whether to encrypt a file or not.
    * Sharing between users.
    * Decrypting files through GUI (functionality exists, GUI part is not done yet).
    * Storing link to shared file in REST service.