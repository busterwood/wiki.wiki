The research for The State Of DevOps report found the following:

# Technical Practices
1. Version Control - keep source code, build scripts and *application configuration* in version control.
2. Deployment Automation - automate the deployment process to enable rapid deployment without human error
2. Continuous Integration - automatically build and test code.  The first step to continuous deployment.
2. Test Automation - automate tests to a level that means when the tests pass the code can be released to production. *Reliable* tests are key, fix flakey tests or place them in *quarantine suite* until they are fixed.
In high-performing teams, the developers are responsible for maintaining the acceptance tests, not a separate QA function.
3. Test Data Management - high-performing teams had access to good test data to support the automated acceptance tests.
4. Trunk-based development - high-performing had short-lived branches, less than a day, and never had code-freezes or stabilization periods.
5. Information Security - high-performing teams cooperated early and often with InfoSec personnel, not just at-the-end.
6. Continuous Delivery - focus on keeping the software deployable at all times, prioritize fixing any anything stopping deployment.  Deploy frequently

# Archiecture
9. Loose coupling - allow teams to work and deploy independently.
10. Empower teams - allow teams to choose tools rather mandate tool choice.  Common infrastructure helps a lot.

### Notes
* high-performing teams can do most of there testing without an integrated environment (independently)
* high-performing teams can release independently of other appplications and services.
* loosely couple architectures enables the high-performing teams to deploy more frequently per developer even as the number of developers increases
* teams must have all the skills needed to code, deploy and operate the application/service

# Management and Monitoring

