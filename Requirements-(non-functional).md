<table>
<tr><th>Req. ID</th><th>Category</th><th>Description</th><th>Issue nr.</th></tr>
<tr><td>NFR1</td><td>Confidentiality</td><td>the app encrypts the files before uploading to Dropbox and the file can
only be decrypted with the private key that the user or recipient holds. (#17 Unfinished due to lack of time)</td><td>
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
<tr><td>NFR3</td><td>Supportability</td><td>Testrpc should be setup and include instructions for quick and less realistic testing , Geth should be setup and include instructions for slower and realistic testing. Travis CI to see that all the tests written, work. (#77 is unfinished due to lack of time)</td><td>
<a href="https://github.com/marinan87/smartsafe/issues/29">#29</a>,
<a href="https://github.com/marinan87/smartsafe/issues/30">#30</a>,
<a href="https://github.com/marinan87/smartsafe/issues/77">#77</a>
</td></tr>
<tr><td>NFR4</td><td>Usability</td><td>User should have to create only one account to use an application. He shouldn't have to create accounts for all systems, that are used by application (eg. Ethereum, Dropbox). **Unfinished**</td><td>
<a href="https://github.com/marinan87/smartsafe/issues/13">#13</a>
</td></tr>
<tr><td>NFR5</td><td>Non-repudiation</td><td>All operations and transactions with uploaded files should be traceable. **Unfinished**</td><td>
<a href="https://github.com/marinan87/smartsafe/issues/28">#28</a>
</td></tr>
</table>