This page documents the team's plans for testing the components of the system. We outline the general testing strategy and the tools used for each component.

During the project, we will do code reviews before the code gets merged into the master branch. This means that changes are made on feature branches, and they only get merged into master after a code review.

We will set up continuous integration for every component of the project. This will check the code automatically after every commit and pull request, which helps us fix issues sooner.

## Parser

We will use theese tools for the parser:
* [AFL](https://lcamtuf.coredump.cx/afl/): fuzzer that employs genetic algorithms in order to efficiently uncover hidden bugs
* [Valgrind](https://valgrind.org/): tool for memory debugging, memory leak detection and profiling
* [Infer](https://fbinfer.com/): a static code analysis tool 

## Frontend

The frontend of the system is implemented with Angular, a Typescript based frontend framework. 

We will use different tools:

* [Cypress](https://www.cypress.io/): complete end-to-end testing library

* [TsLint](https://palantir.github.io/tslint/): extensible static analysis tool that checks TypeScript code for readability, maintainability, and functionality errors

## Backend

The backend of the system is implemented with Django, a Python-based web framework. It provides a REST API, which will be used for communication with the frontend.

We will use these tools for the backend:

- [Postman](https://www.postman.com/): for dynamic testing of the API. It can be used to send custom requests and verify if the responses are correct.

- [Pylint](https://www.pylint.org/): a static analysis tool for Python. It can detect errors in the code without running it.

- [Bandit](https://bandit.readthedocs.io/en/latest/): a security linter for Python to find security issues in the code.