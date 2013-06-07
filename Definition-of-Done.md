The vast majority of the Defend Against Fruit code base has been developed using the following Definition of Done. Any outside contributions are expected to meet or exceed this Definition of Done.

### Code

* Code is in SCM.
* Code is peer reviewed.
* In-line documentation is accurate.
* Python code conforms to [PEP8](http://www.python.org/dev/peps/pep-0008/) (with the exception wrapping lines at 120 characters).
* Code for which a failure would break traceability of production code is unit tested.
_(The build system should never give a false sense of confidence in the production code being built.)_
* Code affecting resiliency of the continuous integration environment is unit tested.
_(Automated tests must ensure PyPIRedirect gracefully handles invalid requests and problems with pypi.python.org.)_
* The unit tests pass in TeamCity.
* Python Garden build configurations pass in TeamCity.

### Integration Tests
* Existing integration tests pass and have been enhanced to cover any new functionality.
_(When creating or integrating a new subsystem, the creation of integration tests can be treated as a separate story.)_

### Wiki Documentation
* Existing wiki documentation is accurate and has been enhanced to cover any new functionality.
_(When creating a new subsystem, authoring high-level wiki documentation can be treated as a separate story.)_
* Links are checked.
* Peer-reviewed
* Second-level peer review performed if reviewers available.