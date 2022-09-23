Welcome to the myFirstSite wiki!

Cypress end to end tests have been setup with github actions and are run against every commit - results can be viewed here:
https://github.com/ByronsFirstOrganization/myFirstSite/actions/workflows/main.yml

The login is a basic hardcoded JavaScript with some cypress tests to verify login success/failure conditions.

The expected workflow would be to run the cypress tests locally before committing (and add/modify tests as needed to cover any new changes). 
Cypress tests would then be run against the branch in github before the merge to the main branch can be approved. 
Any changes made to the main branch are picked up by AWS Code Pipeline which copies the repo to an S3 bucket which is setup with public permissions.

