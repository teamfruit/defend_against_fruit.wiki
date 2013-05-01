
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

<!-- TODO -->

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

    *It's also possible to create this repo layout directly in a configuration file. [^repo-layout-config]*

- **Create Local Repositories**

    Local repos are 

    *Admin → Configuration: Repositories → Local Repositories: **New***

    Fill these fields:
    - Repository Key: **pypi-teamfruit-1-local**
    - Repository Layout: **artifactory-pypi-default**

    Do this again for both **pypi-teamfruit-2-local** and **pypi-teamfruit-3-local**. Three "shelves" have now been established. Artifacts will initially be published to **-1-**, then may be promoted to **-2-**, then **-3-**.

- **Create Virtual Repositories**

    [Virtual repos][artif-virtual-repos] provide a combined view into one or more local and remote repos.

    *Admin → Configuration: Repositories → Virtual Repositories: **New***
    
    Fill these fields:
    - TODO

- **Populate**

    TODO

<!-- from archive -->

## Workflow Example

<!-- TODO -->

### First Time Setup

<!-- TODO -->

#### Fork Defend Against Fruit

In this workflow example, you'll be making a few changes to our silly demo area: [Python Garden][demo-area]. Follow [this guide][fork-a-repo] for instructions on how to fork [Defend Against Fruit][code-repo].

<!-- TODO -->

#### Initialize Config Files

Upon cloning the newly–forked repo, take note of the following files:

    defend_against_fruit/python_garden/pest/
        ci_config/
            ci_bootstrap.py
            ci_run.py
            virtualenv_requirements.txt
            virtualenv_util.cfg.template
        ci.bat

> **`ci.bat`**
>
> Thin wrapper around `ci_config/ci_boostrap.py`.

> **`ci_config/ci_boostrap.py`**
>
> Minimal bootstrapper to pull down the *real* bootstrapper from a configurable location.

> **`ci_config/ci_run.py`**
>
> Called by the *real* bootstrapper to launch the building and testing of the package (*pest*, in this case).

> **`ci_config/virtualenv_requirements.txt`**
>
> Requirements to be installed by the *real* bootstrapper into the virtualenv.

> **`ci_config/virtualenv_util.cfg.template`**
>
> The boilerplate for a configuration file. A real config file should be generated from this template. The generated config file is used by the bootstrapping scripts.

The root of `defend_against_fruit` contains a convenience script for generating a config file from the templates. Run it like so, but with the `<...>` fields filled in:

    python_garden> set PYPI_SERVER_BASE=<...>
    python_garden> set PYPI_PUSH_USERNAME=<...>
    python_garden> set PYPI_PUSH_PASSWORD=<...>
    python_garden> python process_config_templates.py

***Let's test it out!*** Simply run `ci.bat` and it should complete successfully:

    defend_against_fruit/python_garden/pest> ci

<!-- TODO -->

#### TeamCity Build Configuration

<!-- TODO -->

### Modify Python Garden: Pest

<!-- TODO -->

#### Design a New Feature

<!--TODO: design a simple feature -->

#### Add Unit Tests for Feature

<!-- TODO: Add unit tests -->

Since we haven't implemented the feature yet, these new tests should fail. At the top of the project directory, run the `ci` script, and observe that the tests fail:

    defend_against_fruit\python_garden\pest> ci

#### Implement Feature

<!-- TODO: add feature -->

Re-run the `ci` script and observe that all of the tests now pass:

    defend_against_fruit\python_garden\pest> ci

#### Test on Server

First, ensure that the most recent run of the TeamCity build configuration in question is not in a failed state. We don't want to compound any existing issues.

Next, push the change so that TeamCity notices it. Ensure that the kicked–off build passes.

Finally, take a look in Artifactory to see the newly-published build and artifacts.

<!-- TODO: Add more - maybe some screenshots? -->

## Custom Project

<!-- TODO -->

### Copy config files

<!-- TODO -->

### Run config initializer

<!-- TODO -->




<!----------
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

<!-- Reference Pages -->

[artif-virtual-repos]: http://wiki.jfrog.org/confluence/display/RTF/Virtual+Repositories "Virtual Repositories"

[fork-a-repo]: https://help.github.com/articles/fork-a-repo "Fork A Repo"

<!-- Related Code Repo Links -->

[code-repo]: https://github.com/teamfruit/defend_against_fruit "Defend Against Fruit"

[demo-area]: https://github.com/teamfruit/defend_against_fruit/tree/master/python_garden "Python Garden"
