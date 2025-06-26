A Release Script should:
- checkout the updated candidate-review branch
- verify that all the involved projects are on the same version for both client and server projects
- check if the npm packages for latest version of client projects are present on github registry
- run the tests for all the projects
- tag all the repos with the provided tag
- merge everything to the candidate branch
- update the nightly deployment