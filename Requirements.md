<p id="yui_3_17_2_1_1475309263330_148"><b id="yui_3_17_2_1_1475309263330_147">Functional
requirements</b>. You have
understood <i>why</i> the system will be built, and for <i>whom</i> it is
useful. You have explained this in the Wiki. </p><p>

</p><p id="yui_3_17_2_1_1475309263330_155">You
understand <i>what</i> is going to be built and have broken the functionality
down into functional requirements. After reading the requirements, it is
possible to understand who will be the users of the application and what will
the system do for these users. </p><p>

At least two of the functional
requirements are detailed in the selected format (use case, specification,wireframes,
...). Links between detailed requirements and tasks in issue tracker are
present.</p>

* Uploading file to Dropbox and getting a shareable link
* Encryption and decryption of both the file and the link with the user’s private and public
keys
* Storage of both the encrypted link and the hash of the file on the Ethereum blockchain
network


<p><b>Non-functional
requirements</b>. You have
listed the most important non-functional requirements. There is at least five <i>measurable</i>
non-functional requirements present. You have noted the requirements down in
the Wiki. Reading the requirements, it is possible to understand how you are
going to measure whether the system satisfies a given requirement. </p><p>

</p><p id="yui_3_17_2_1_1475309263330_149">Non-functional
requirement include the initial architectural choices listing what technologies
you are going to use in order to complete the project. </p>

* Confidentiality ­­ the app encrypts the files before uploading to Dropbox and the file can
only be decrypted with the private key that the user holds
* Integrity ­­ the blockchain guarantees immutability through the use of a consensus
algorithm (in the case of Ethereum, this is currently Proof Of Work) to verify that the data
has not changed. If we store the hash of the file on it, the user can be certain it is the
same file they uploaded previously.
* Operability ­ the application needs to be lightweight and incur minimal download/upload
delay (see issues #10 and #19).
