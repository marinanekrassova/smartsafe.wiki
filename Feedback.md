Estimated time: 20-25 hours

Feedback from reddit:  
Most useful:  
https://www.reddit.com/r/Accounting/comments/5igvgl/looking_for_feedback_on_our_software_application/

https://www.reddit.com/r/ethereum/comments/5hyrb5/looking_for_advice_on_a_blockchain_idea/
https://www.reddit.com/r/finance/comments/5igx75/looking_for_feedback_on_our_software_application/

---

Here we keep our notes from meetings with supervisor and clients.
Please make sure that all important stuff discussed on these meetings has its trace on this page.
If we decided on the meeting that some general action is required to be taken, make sure that the corresponding issue is  created in Project [Smartsafe-Org](https://github.com/marinan87/smartsafe/projects/3). This issue should be linked from corresponding action point on this page.

Actual status of all created action points:

| AP# | Description | Meeting | Link to issue | Status | Comment |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | we need to contact potential clients ASAP | [19.10](https://github.com/marinan87/smartsafe/wiki/Meeting-notes#19102016) | [#48](https://github.com/marinan87/smartsafe/issues/48) | Open |  |
| 2 | non-functional requirements must be adapted | [19.10](https://github.com/marinan87/smartsafe/wiki/Meeting-notes#19102016) | [#49](https://github.com/marinan87/smartsafe/issues/49) | Open |  |

## 08.12.2016 - Meeting with Priisalu

Possible use cases
- Create a system to claim ownership of cat pictures.
- Archiving
- Forensics
- Notaries, but this market could prove the hardest to get into

Other notes:
- Blockchain provides immutability, but not confidentiality
- Most of the stuff on it is achieved via RandomFn or HashFn (not symmetric or asymmetric crypto)
- This timestamping needs legal weight when used out of a industry domain


## 10.10.2016

### Input from Liisi
Academic - Lambert
Client - contact Eliko (Liisi)

Use as much existing functionality as possible, APIs, services etc

Encrypting logic
- CPN Tools, model, simulate (way too much work for this project, basically masters thesis) needs skill, time
- Sequence diagram (pragmatic solution)
- Another option: use PGP. easier


Notify user:
multisig

study features of ethereum. don't use ethereum as a donkey. 
try to use smart contracts 
use blockchain as a transaction machine

one person looks into ethereum
others get started with parts that don't directly depend on whether we use ethereum/multisig fully or not (the parts that we need to do anyways- ui, saving the link, connecting to dropbox etc)

presentation
- reqs
- there are alternatives (say what they are), and we need to study them further


### Marina's notes
Short summary of today's meeting:

* 1) Supervisor suggests a blockchain-centric, not a blockchain-backed approach.
* 2) We still need a REST service, but its responsibilities would be limited.
* 3) We should look into smart contracts & Solidity.
* 4) We need a volunteer among us to try out a blockchain-centric approach. 
* 5) We need a sequence diagram to visualize a protocol for uploading and sharing a file. The textual description is too long, we need to capture an essence in a diagram. The best possible thing would be to model and validate this protocol using CPN tools, but as no one of us has had any experience with this software, this is out of question.
* 6) We might need to adjust our functional requirements. Supervisor suggests to investigate first carefully, what could be done using solely blockchains, and then to reconsider our requirements.
* 7) On Thursday presentation, we could mention that there are multiple approaches to solve our problem.


### Additional comments from Taavi

A little extra information:
* 1) smart contracts or multi-sig transactions should be used for sharing links to files
* 2) as I understand the REST service would be stripped down to a simple address book (for something us to monetize on). Not really sure if the exchange of encrypted symmetric keys would be implemented on blockchain (transaction data fields? multi-sig transactions?)
* 5) I guess two diagrams need to be drawn then, one specifying our initial approach and the second for purely blockchain centered one?
* 7) This seems to be asserted over and over, yet I'm not sure where this info is taken from either. Ained.ttu.ee specifies uploading wiki+other documents.

Supervisor objected to our solution of using "age-old" technologies (REST) when the same work could be done using Ethereum (smart contracts). I objected that everything being logged in the public ledger is not something one might think of beneficial, but for anonymity's sake would rather not let sharing of files be documented (our REST service would provide some weak guarantees in this regard). Moreover, having sharing of files publicly logged ensures that there's traceability and non-repudiation.


## 19.10.2016

* some of the grading criteria for the 1st iteration are considered as not met (3 points out of 15 are lost)
* we managed to regain some points
* [**AP1**](https://github.com/marinan87/smartsafe/issues/48): **we need to contact potential clients ASAP**
* contacts at Ignite, PoY, Eliko
* [**AP2**](https://github.com/marinan87/smartsafe/issues/49): **non-functional requirements must be adapted**. See [here](https://drive.google.com/open?id=0Byw4AEomZK2eMnRpMldLQjFZZ3c) (Figure 14) to get an idea, how exactly
* turned out that the high-level architecture diagram is really needed
* functional requirements need to be revised together with representatives of potential clients
* strive to have constant feedback from clients and make adaptations in an agile way

## 24.11.2016 - Italians
* Met with some Italian entrepreneurs
* Talked to them about our idea
* Got some very good advice about pitching our app, looking for potential areas of use (patents, notary etc)

## 08.12.2016 - Meeting with Ignite
Some notes:
* End user doesn't want to deal with explicitly handling payment (handling gas/ether). On the other hand, having a small monthly fee would be okay.
* We should be aware of Ethereum shortcomings - transactions per second, cost of a transaction etc
 * Currently putting one file into chain would cost around 4-5 cents (TODO verify this)
 * If possible, we should find a way to make transactions take less gas (1 cent would be good)
* Usability is very important
* One possible enhancement: E-mail integration
 * User gets an email with file he needs to sign
 * He signs it (through our app?), sends signed file back via e-mail
 * File is also backed up on the chain.
* Mobile app is also possibility for convenience and usability
* Sharing channel needs to be secure (smart contracts are better for this than central server)
* Read about 'lightning network' - if there is an equivalent for Ethereum, how far has it been developed etc
 * It would solve many problems with scalability, speed, (ether and gas management?)
* What we should figure out and write down to make it a real thing:
 * Value propositions (for example use business model canvas)
    * More specific client segments
    * Concurents
    * Risk management
    * Time management??
    * Use cases
* Our app at it's current state is best used for archiving
 * One possible use case would be accountants/book-keepers.
 * For accountants it would be important that we could guarantee that file would still be accessible and in the same condition in 7 years, since it's required they keep all files for that long.
 * Possibly apartment co-operatives (korteriühistud), but in this case desktop app might not cut it - we'd probably need a web app, since it doesn't need installing and is more comfortable to access.
* Another possible enhancement: backing data up into multiple locations, for example using (local) database in addition to Dropbox.
* A file would have legal value if it was signed and if blockchain account was connected to a real person (who us verified by a third party, like the police).
