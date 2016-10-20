## Roles in project 
<p>Currently responsibilities are distributed as follows:</p>
* [Peeter](https://github.com/peeterkk) - Go/NodeJS (<-> Ethereum) application + Promotion
* [Jaroslav](https://github.com/jakulikov) - Go/NodeJS (<-> Ethereum) application + Crypto stuff
* [Liisi](https://github.com/LiisiMotsharg) - UI/UX
* [Marina](https://github.com/marinan87) - RESTful web service + Integration
* [Taavi](https://github.com/lasertunguus) - RESTful web service + Go/NodeJS application + Promotion

Everyone is a developer and each has the responsibility to write code, perform black-box testing, maintain documentation, as well as review work done by others.
There's no project manager/team lead, all major design problems are settled in group chat or during recurring meetings.

## Communication means
Thursday evenings and Saturday are reserved for collaborative work, if needed. Fleep chat is in use for communication purposes plus we have exchanged our phone numbers for urgent cases. A private group Smartsafe is created in TUT Outlook and each team member has shared his/her availability calendar. Project documentation (UML diagrams, submissions, presentation slides) are stored on SharePoint. Links to collaboration tools can be found on the [Useful links](https://github.com/marinan87/smartsafe/wiki/Useful-links) Wiki page.

## Work process

### How are we going to build the accepted solution?
<p>Tasks will be assigned according to specializations and busyness of group members. By default, we assume that the person who created the task will do the implementation (creator = assignee), but upon agreement with task creator any other member can take it over. As a part of an overall quality management strategy, each member is obliged to write automated unit tests for his/her code. After task is implemented, it goes to verification phase, which involves black box testing (according to task's acceptance criteria) and code review (according to general coding guidelines). Since we don't have a dedicated QA engineer in our team, manual verification will be done by the person who reviews the task. Verification of the task should be done by person who specializes on the same part as the implementer. Generally, this means that we have following groups of reviewers:
<ul>
<li>Peeter, Jaroslav, Taavi - client-related tasks
<li>Taavi, Marina - server-related tasks
<li>(TBD) Liisi is an exception from this rule. She could be reviewed by anyone and can do the reviews for anyone.
</ul>
</p>

### When do we consider something ready to be published to the target group for review?
We plan to build a working prototype as early as possible. First results are meant to be ready for demonstration to primary clients near the end of iteration 2. Final application will be ready for demonstration to the target group at the end of iteration 3. See [Milestones] (https://github.com/marinan87/smartsafe/milestones) page.
 
### How do we gather feedback from the end users?
We will work in close collaboration with our primary clients and demonstrate them intermediate results as early as possible. We strive to work in an agile way and are ready to accommodate the requirements as soon as we recognize the need for it. Managing requirements will be organized using this tool: [requirements-bazaar.org] (https://requirements-bazaar.org). Final feedback will be received via the SurveyMonkey questionnaire.

### What is the definition of DONE on a task?
<ol>
<li> Working code is committed to repository.
<li> All acceptance criteria for the task are met.
<li> No violations of coding guidelines.
<li> No TODOs of FIXMEs in the code (exception - when TODO is accompanied by the number of corresponding story).
<li> No commented out code & No dead code.
<li> Code is sufficiently covered by unit (and service) tests.
<li> Peer review completed (also includes manual testing).
<li> All models, documentation, etc. are updated on the Wiki.
</ol>
Note that besides this formal definition of DONE for us, developers, there is also more broader notion of Accepted. Each task that deals with the implementation of some functionality is considered Accepted after it has been approved by someone from our primary clients' representative.

### Which channels are we going to use to market your solution? 
Our supervisor, Alexander Norta, has kindly offered some potential customers using his own contacts. We are also going to present our project via [Reddit](http://www.reddit.com) and [Habrahabr](http://habrahabr.ru). 