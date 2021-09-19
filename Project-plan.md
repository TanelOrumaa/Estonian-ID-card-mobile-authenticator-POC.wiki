# Roles in project
Tanel: Team leader, Developer, Tester

Henrik: Android UI/UX, Requirements Engineer, Documentation

Kevin: Scrum master, Developer, Tester

Lemmo: Product owner, Developer, Tester

# Communication means
Main information exchange is conducted through in-person meetings. Specifying smaller details is done over email.

# Work process
**How and using what materials is the customer going to understand what you are going to build?**

The customer has access to the project during the entire process via the open source GitHub repository and we will discuss with the customer what we are building during the in-person meetings as well.

# Scope
**Tasks for Sprint 2:**
1. [MOB-7] Create an UML diagram for the authentication app - Jira (atlassian.net)
1. [MOB-9] Set up a base Android project (empty activity) - Jira (atlassian.net)
1. [MOB-11] Create UI paper prototype - Jira (atlassian.net)
1. [MOB-12] Create a view for asking PIN 1 from the user - Jira (atlassian.net)
1. [MOB-13] Create a view for asking PIN 2 from the user - Jira (atlassian.net)
1. [MOB-14] Create a view to display user NIN (national identity number) and name - Jira (atlassian.net)
1. [MOB-15] Investigate whether there exists an NFC library that suits the project - Jira (atlassian.net)
1. [MOB-16] Implement the NFC library - Jira (atlassian.net)
1. [MOB-18] Implement asking information from the ID card - Jira (atlassian.net)
1. [MOB-21] Generate authentication JWT token with the information taken from the ID card - Jira (atlassian.net)
1. [MOB-24] Implement notifications to the user - Jira (atlassian.net)
1. [MOB-26] Document error codes - Jira (atlassian.net)
1. [MOB-33] Set up CI/CD for the project - Jira (atlassian.net)

There is one task out of 13 with a time estimate over 16 hours (MOB-15) (<10%). No task exceeds 40 hours.

**How do you determine that the customer is accepting your solution proposal?**

The customer is asked to give feedback when new features are implemented.

**How are you going to internally build the accepted solution (who assigns the tasks, who is going to implement it, will the tests be written, will code be reviewed, who is going to verify, who is doing the validation, etc.)**

Team leader will assign tasks. All developers will implement the tasks assigned to them. Tests will be written (unit tests and likely system tests). Code can be reviewed by all teams members (two accepts needed per commit to approve it). All members will be responsible for verification
Client will do the validation at the end of the sprint (acceptance testing).

**When do you consider something ready to be delivered to the customer for review?**

After the new features pass the manual and automated testing.

**How do you gather feedback from the customer and/or end users?**

In face-to-face meetings and via email.

**What is the definition of DONE on a task**

Tasks can be considered done after a code review is completed (accepted by at least 2 developers) and verification passes.
