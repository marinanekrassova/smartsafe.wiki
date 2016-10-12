## Functional Requirements
<table>
<tr><th>Req. ID</th><th>Description</th><th>Issue nr.</th></tr>
<tr><td>FR1</td><td>On the first run of the client app an account should be created for a user</td><td><a href="https://github.com/marinan87/smartsafe/issues/13">#13</a></td></tr>
<tr><td>FR2</td><td>A file should be encrypted before uploading to Dropbox</td><td><a href="https://github.com/marinan87/smartsafe/issues/1">#1</a></td></tr>
<tr><td>FR3</td><td>Uploading encrypted file to Dropbox and getting a shareable link</td><td><a href="???">not yet exists</a></td></tr>
</table>


TODO: 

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
only be decrypted with the private key that the user or recipient holds
* Integrity ­­ the blockchain guarantees immutability through the use of a consensus
algorithm (in the case of Ethereum, this is currently Proof Of Work) to verify that the data
has not changed. If we store the hash of the file on it, the user can be certain it is the
same file they uploaded previously.
* Operability ­ the application needs to be lightweight and incur minimal download/upload
delay (see issues #10 and #19).
