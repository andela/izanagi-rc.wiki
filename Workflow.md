## This is the recommended Git workflow to enable easy review:

#### Fork the repository on your Github account.

#### Clone the repository on your local machine.
At this point, your will only be having one branch (master), create a new branch (develop) off master branch.
All your work should done on the develop branch.

#### Commit messages
see https://github.com/andela/izanagi-rc/wiki/Commit-Message-Convention

see commit id at chore in pivotal tracker

### Push Requests 
When ready for review, push your latest develop branch code to Github.
On Github, create a Pull Request as specified here.

https://github.com/andela/izanagi-rc/wiki/Pull-Request-Naming-and-Description-Convention

#### Description: see link below
https://github.com/andela/izanagi-rc/wiki/Pull-Request-Naming-and-Description-Convention

This will make it easy for the reviewer to comment through your code at one glance as opposed to moving in between your commits.

##Integrations
The following 3 integrations should be on your repository:
#### Tests:
##### Code Integration
* CircleCI
* Coveralls
##### Code Quality
* Bithound/HoundCI

Then include the badges for your integration on the README

#### Functionality checks
* Check and double check your functionality. You can schedule time during my office hours to talk about your progress and how you can improve on what you’re currently doing.
* Reach out to your colleagues to help you review your app’s functionality and code. Ensure you’ve gotten at least 2 other people to look at and critique your work.
* Your code should be well commented to enable easy understanding of what you where doing.
* Double check against the requirements. Ensure you are meeting all the requirements for the CP. EC, Catching errors properly, UI considerations, etc.
