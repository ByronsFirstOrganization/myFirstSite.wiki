# Description
Cypress end to end tests have been setup with GitHub actions and are run against every commit - results can be viewed here:
https://github.com/ByronsFirstOrganization/myFirstSite/actions/workflows/main.yml

The login is a basic hardcoded JavaScript with some cypress tests to verify login success/failure conditions.

The expected workflow would be to run the cypress tests locally before committing (and add/modify tests as needed to cover any new changes). 
Cypress tests would then be run against the branch in GitHub before the merge to the main branch can be approved. 
Any changes made to the main branch are picked up by AWS Code Pipeline which copies the repo to an S3 bucket which is setup with public permissions.


# Learnings
- Simple AWS Code Pipeline setup
- Using S3 buckets and some simple permissions management
- Basic Cypress end to end test setup and scripting 
- Basic GitHub usage (using GitHub Desktop)
- Basic GitHub actions setup
- Basic setup of Visual Studio Code IDE
- Setting up a budget in AWS Budgets / Cost Explorer