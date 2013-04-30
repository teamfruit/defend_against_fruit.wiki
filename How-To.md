
<!-- Python Continuous Deployment -->

<!-- 
En dash: –
Em dash: —
Arrow: →
 -->

## Overview

This solution aims to provide a quick and simple way to package, test, and publish a Python package from within a virtual environment ([virtualenv](https://pypi.python.org/pypi/virtualenv)). It boils down to running the following command inside the project directory:

    > ci --publish

If not previously run, this script will handle the virtualenv bootstrapping from (nearly) scratch, requiring only a base Python installation and a few configuration files.

Afterward—and on every subsequent run—the script enters the virtualenv, runs the package's unit tests, builds the package, and publishes it to the artifact repository along with traceability metadata.

Each step is only run if the prior step succeeded, so anyone consuming this artifact can be sure that it has passed all of its unit tests. In many cases, this level of testing is not stringent enough for end–users. For these situations, the packages may have to pass additional rounds of tests. Each time a round has passed, the artifact can be promoted to a repository with greater visibility.

Promotion is accomplished through a script as well; for example:

    > promote-build --name "My Build" --number 42

<!--
Reword and Include:
- In this way, Jane—who needs access to the bleeding–edge version of Foo—can use it, while Tom—who only requires a stable version...
 -->

<!-- TODO: Add more stuff about promotion. -->

## Setup
### Workstation

- [**Python**][dl-python]

    Grab the latest Python 2 installer, as Python 3 support is untested.

- [**Git**][dl-git]
    
    Required if following the *Workflow Example* below.

### Server

- [**TeamCity**][dl-tc]

    The free version of TeamCity is more than adequate for purposes of demonstration. Follow [this guide to install and configure TeamCity][tc-install-guide]. Poke around the public [TeamCity Demo Server][tc-demo] to get a feel for the interface.

- [**Artifactory Pro**][dl-artif]

    Only the "Pro" version supports builds, promotion, attributes, and other features necessary for this solution to work. JFrog provides a free, 30-day trial period of the "Pro" features. Follow [this guide to install and configure Artifactory][artif-install-guide]. Poke around the public [Artifactory Demo Server][artif-demo] to get a feel for the interface.

#### Artifactory Pro

Some additional setup is required to get Python working well with Artifactory.

- **Python Repository Layout**

    *Admin → Configuration: Repository Layouts → **New***

    Fill these fields:

    - Layout Name: `artifactory-pypi-default`
    - Artifactory Path Pattern: `[orgPath]/[module]/[archiveName<\w+>]-[baseRev](-[buildTag<\w+>])(-[pythonTag<py\d+>])(-[abiTag<\w+>])(-[platformTag<\w+>]).[ext]`
    - Folder Integration Revision RegExp: `.*`
    - File Integration Revision RegExp: `.*`

    Save the layout.

    *It's also possible to create this repo layout directly in a configuration file. [^repo-layout-config]*

- **Create Local Repos**

    *Admin → Configuration: Repositories → Local Repositories: **New***

    Fill these fields:
    - Repository Key: **pypi-teamfruit-1-local**
    - Repository Layout: **artifactory-pypi-default**

    Do this again for both **pypi-teamfruit-2-local** and **pypi-teamfruit-3-local**.

- **Create Virtual Repos**

    

<!-- multiple shelves -->

- **Populate**

<!-- from archive -->

## Workflow Example
### First Time Setup
#### Forks Python Garden
#### Initialize Config Files
#### TeamCity Build Configuration
### Modify Python Garden
#### Design a New Feature
#### Add Unit Tests for Feature
#### Implement Feature
### Test on Workstation
<!-- > ci -->
### Test on Server
#### Ensure TeamCity is Happy
#### Push Change
#### Ensure TeamCity is Still Happy
## Custom Project
### Copy config files
### Run config initializer

<!---------
    Notes
------------>

[^repo-layout-config]: Artifactory seems to store its repository layouts in "etc/artifactory.config.latest.xml". Adding the following layout to the repoLayouts section will make it appear in Artifactory, even in the open source version:

        ```xml
        <repoLayout>
            <name>artifactory-pypi-default</name>
            <artifactPathPattern>[orgPath]/[module]/[archiveName&lt;\w+&gt;]-[baseRev](-[buildTag&lt;\w+&gt;])(-[pythonTag&lt;py\d+&gt;])(-[abiTag&lt;\w+&gt;])(-[platformTag&lt;\w+&gt;]).[ext]</artifactPathPattern>
            <distinctiveDescriptorPathPattern>false</distinctiveDescriptorPathPattern>
            <folderIntegrationRevisionRegExp>.*</folderIntegrationRevisionRegExp>
            <fileIntegrationRevisionRegExp>.*</fileIntegrationRevisionRegExp>
        </repoLayout>
        ```

<!--------------------
    Link References
---------------------->

<!-- Downloads -->

[dl-python]: http://www.python.org/download/ "Download Python"
[dl-git]: http://git-scm.com/downloads "Git - Downloads"
[dl-tc]: http://www.jetbrains.com/teamcity/download/index.html "Download TeamCity"
[dl-artif]: https://secure.artifactoryonline.com/registration/evaluateaddons.html "Evaluate Artifactory Pro"

<!-- Installation Guides -->

[tc-install-guide]: http://confluence.jetbrains.com/display/TCD7/Installing+and+Configuring+the+TeamCity+Server "Installing and Configuring the TeamCity Server"
[artif-install-guide]: http://wiki.jfrog.org/confluence/display/RTF/Installing+Artifactory "Installing Artifactory"

<!-- Public Demo Servers -->

[tc-demo]: http://teamcity.jetbrains.com/ "TeamCity Demo Server"
[artif-demo]: http://repo.jfrog.org/artifactory "Artifactory Demo Server"
