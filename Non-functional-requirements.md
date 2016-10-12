<table>
<tr><th>Req. ID</th><th>Category</th><th>Description</th><th>Issue nr.</th></tr>
<tr><td>NFR1</td><td>Confidentiality</td><td>the app encrypts the files before uploading to Dropbox and the file can
only be decrypted with the private key that the user or recipient holds</td><td>
<a href="https://github.com/marinan87/smartsafe/issues/17">#17</a>,
<a href="https://github.com/marinan87/smartsafe/issues/25">#25</a>,
<a href="https://github.com/marinan87/smartsafe/issues/33">#33</a>,
<a href="https://github.com/marinan87/smartsafe/issues/37">#37</a></td></tr>
<tr><td>NFR2</td><td>Integrity</td><td>the blockchain guarantees immutability through the use of a consensus
algorithm (in the case of Ethereum, this is currently Proof Of Work) to verify that the data
has not changed. If we store the hash of the file on it, the user can be certain it is the
same file they uploaded previously.</td><td>
<a href="https://github.com/marinan87/smartsafe/issues/22">#22</a>,
<a href="https://github.com/marinan87/smartsafe/issues/23">#23</a>,
<a href="https://github.com/marinan87/smartsafe/issues/26">#26</a>,
</td></tr>
<tr><td>NFR3</td><td>Operability</td><td>the application needs to be lightweight and incur minimal download/upload
delay</td><td>
<a href="https://github.com/marinan87/smartsafe/issues/10">#10</a>,
<a href="https://github.com/marinan87/smartsafe/issues/19">#19</a>
</td></tr>
<tr><td>NFR4</td><td>Usability</td><td>User should have to create only one user account to use an application. He shouldn't have to create accounts for all systems, that are used by application (eg. Ethereum, Dropbox).</td><td>
<a href="https://github.com/marinan87/smartsafe/issues/13">#13</a>
</td></tr>
<tr><td>NFR5</td><td>Integrity</td><td>All operations and transactions with uploaded files should be traceable.</td><td>
<a href="https://github.com/marinan87/smartsafe/issues/28">#28</a>
</td></tr>
</table>

You have listed the most important non-functional requirements. There is at least five <i>measurable</i>
non-functional requirements present. You have noted the requirements down in
the Wiki. Reading the requirements, it is possible to understand how you are
going to measure whether the system satisfies a given requirement. </p><p>

</p><p id="yui_3_17_2_1_1475309263330_149">Non-functional
requirement include the initial architectural choices listing what technologies
you are going to use in order to complete the project. </p>

* Confidentiality ­­ the app encrypts the files before uploading to Dropbox and the file can
only be decrypted with the private key that the user or recipient holds (Issues: #37, #33, #25, #17)
* Integrity ­­ the blockchain guarantees immutability through the use of a consensus
algorithm (in the case of Ethereum, this is currently Proof Of Work) to verify that the data
has not changed. If we store the hash of the file on it, the user can be certain it is the
same file they uploaded previously. (Issues: #26, #23, #22)
* Operability ­ the application needs to be lightweight and incur minimal download/upload
delay (Issues #10 and #19).
* Usability  User should have to create only one user account to use an application. He shouldn't have to create accounts for all systems, that are used by application (eg. Ethereum, Dropbox). (Issues: #13)
* Integrity  All operations with uploaded files like sharing should be traceable. (Issues: #28)