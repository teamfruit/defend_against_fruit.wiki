- [Overview](How-To#overview)
- [CI Component Topology and Vendor Choices](How-To#ci-component-topology-and-vendor-choices)
- [One-Time Setup](How-To#one-time-setup)
    - [Workstation: One-Time Setup](How-To#workstation-one-time-setup)
    - [Server: One-Time Setup](How-To#server-one-time-setup)
        - [Server-Hosted Vendor Selections](How-To#server-hosted-vendor-selections)
        - [Additional Artifactory Pro Setup](How-To#additional-artifactory-pro-setup)
- [Learning from Python Garden](How-To#learning-from-python-garden)
    - [Configuring Python Garden](How-To#configuring-python-garden)
    - [Let's test it out!](How-To#lets-test-it-out)
    - [Experiment with a Change to Python Garden](How-To#experiment-with-a-change-to-python-garden)
        - [Design a New Feature](How-To#design-a-new-feature)
        - [Add Unit Tests for Feature](How-To#add-unit-tests-for-feature)
        - [Implement Feature](How-To#implement-feature)
        - [Test on Server](How-To#test-on-server)
- [Applying Defend Against Fruit to a Custom Project](How-To#applying-defend-against-fruit-to-a-custom-project)
- [Footnotes](How-To#footnotes)
    - [Why orgPath](How-To#why-orgpath)
    - [Repository Layout Configuration File](How-To#repository-layout-configuration-file)
    - [Virtual Repo Example](How-To#virtual-repo-example)


# Overview

Defend Against Fruit aims to provide a quick and simple way to package, test, and publish a Python package from within a virtual environment ([virtualenv][virtualenv-docs]). It boils down to running the following command inside the project directory:

    > ci --publish

If not previously run, this script will handle the virtualenv bootstrapping from (nearly) scratch, requiring only a base Python installation and a few configuration files.

Afterward—and on every subsequent run—the script enters the virtualenv, runs the package's unit tests, builds the package, and publishes it to the artifact repository along with dependency metadata. Each step is only run if the prior step succeeded, so anyone consuming this artifact can be sure it has passed all of its unit tests.

As [part of Continuous Deployment (CD)][wiki-promotion-theory], we need a mechanism to promote artifacts to higher levels of visibility. Artifactory Pro exposes just such a mechanism through its [REST API][artif-rest-api-build-promotion]. We have manually verified the build information Defend Against Fruit publishes is sufficient for promotion.

It is important that [no artifacts are promoted above the level of their dependencies][wiki-library-details]. We intend to build a [proper promotion script][backlog-15] which enforces that rule, but we have not yet done so. Consequently, the only promotion related code which currently exists is in a crude [integration test tool][integration-test-tool].

<!-- TODO: Add more stuff about promotion -->

# CI Component Topology and Vendor Choices

<a id="wiki-vendor-choices-dia"></a>![CI Component Topology and Vendor Choices][diagrams-how-to-components-png]

- [Visio Format][diagrams-how-to-components-vsd]
- [PDF Format][diagrams-how-to-components-pdf]

# One-Time Setup

Defend Against Fruit requires minimal setup on your workstation and bit more server-side setup.

## Workstation: One-Time Setup

- [**Python**][dl-python]

    Grab the latest Python 2 installer, as Python 3 support is untested.

- [**Git**][dl-git]
    
    Only required if following the [Learning from Python Garden][wiki-learning-from-python-garden] below.

## Server: One-Time Setup

Implementation and testing of Defend Against Fruit required the following:

1. A source code repository
2. An automated build system (executed in a CI environment)
3. A build artifact repository

> These correspond to the three components illustrated in the [role of the artifact repository][wiki-artif-repo-role].

Based on our needs, we have chosen a product for each of these.

### Server-Hosted Vendor Selections

- The source code repository, [**Git**][dl-git]

    We recommend Git, but plenty of great alternatives exist. The [Learning from Python Garden][wiki-learning-from-python-garden] below will use Git.

- The CI server, [**TeamCity**][dl-tc]

    The free version of TeamCity is more than adequate for purposes of demonstration. Follow [this guide to install and configure TeamCity][tc-install-guide]. Poke around the public [TeamCity Demo Server][tc-demo] to get a feel for the interface.

    > Hint: To log in to the TeamCity demo server, click the "Login as a Guest" link.

- The artifact repository, [**Artifactory Pro**][dl-artif]

    Only the "Pro" version supports builds, promotion, attributes, and other features required by Defend Against Fruit. JFrog provides a free, 30–day trial period of the "Pro" features. Follow [this guide to install and configure Artifactory][artif-install-guide]. Poke around the public [Artifactory Demo Server][artif-demo] to get a feel for the interface.

    > The design of Defend Against Fruit is indifferent to your choice of CI server and source control repository. In contrast, Defend Against Fruit contains code specific to [Artifactory Pro's REST API][artif-rest-api].

### Additional Artifactory Pro Setup

Some additional setup is required to get Python working well with Artifactory.

- **Python [Repository Layout][artif-repo-layouts]**

    Both [Pip][pip-docs] and [Easy Install][easy-install-docs] can find packages in—and install packages from—a "simple layout". This is an easy layout to create in Artifactory as it consists of just `package-name/package-archive`. For example, `nose/nose-1.3.0.tar.gz`. To browse a live simple layout, [take a look at the pypi.python.org simple layout][pypi-simple].

    ![Artifactory Repository Layouts][screen-artif-repo-layouts]

    > *Admin → Configuration: Repository Layouts → __New__*
    > 
    > Fill these fields:
    >
    > - Layout Name: `artifactory-pypi-default`
    > - Artifactory Path Pattern ([see footnote][wiki-why-orgpath]):
    >
    >    ```
    >    [orgPath]/[module]/[archiveName<\w+>]-[baseRev](-[buildTag<\w+>])(-[pythonTag<py\d+>])(-[abiTag<\w+>])(-[platformTag<\w+>]).[ext]
    >    ```
    >
    > - Folder Integration Revision RegExp: `.*`
    > - File Integration Revision RegExp: `.*`
    >
    > *It's also possible to create this repo layout directly in a configuration file ([see footnote][wiki-repo-layout-config-file]).*

- **Create [Local Repositories][artif-local-repos]**

    Local repos are stored and maintained by the Artifactory instance. Each local repo must conform to a repository layout. For [promotion][wiki-promotion-theory] to work, we'll define several similarly named local repositories (our "shelves"). Artifacts will initially be published to the "lowest" shelf.

    ![Artifactory Repositories][screen-artif-repos]

    > First, create the lowest shelf.
    >
    > *Admin → Configuration: Repositories → Local Repositories: __New__*
    >
    > Fill these fields:
    > - Repository Key: `pypi-teamfruit-1-local`
    > - Repository Layout: `artifactory-pypi-default`
    >
    > Then create the middle shelf, `pypi-teamfruit-2-local`,
    > followed by the top shelf, `pypi-teamfruit-3-local`.
    >
    > Finally, create a repository for storing external Python packages: `pypi-mirror-local`.

- <a id="wiki-create-a-remote-repo"></a>**Create a [Remote Repository][artif-remote-repos]**

    A remote repo is one which looks local, but is actually grabbing files from an external repository.

    To prevent `pip` and `easy_install` from needing to look outside of Artifactory, `pypi.python.org` can be set up as a remote repository.

    > 1. [Install the "PyPI Redirect" proxy][wiki-pypi-redirect]. This proxy acts as an interface between Artifactory and `pypi.python.org`.
    > 2. Create a remote repo in Artifactory:
    >
    >    *Admin → Configuration: Repositories → Remote Repositories: __New__*
    >
    >    Fill these fields:
    >    - Repository Key: `pypi-remote`
    >    - URL: `http://localhost:9292/`
    >    - Checksum Policy: `Ignore and pass-through`
    >    - Advanced Settings → Repository Layout: `artifactory-pypi-default`
    >
    >    > Note that 9292 is the default port for the proxy. If you are running the proxy on a different port, use that one in the URL field instead.

    Artifactory should now be able to serve `pypi.python.org` packages.

- **Create [Virtual Repositories][artif-virtual-repos]**

    Since promotion moves artifacts across repos, it's often desirable to have a combined view of several repos. Virtual repos allow for exactly this ([see footnote][wiki-virtual-repo-example]).

    > The interface to create a virtual repo can be found at:
    >
    > *Admin → Configuration: Repositories → Virtual Repositories: __New__*
    >
    > Create three virtual repos with the Repository Key and Selected Repositories as described below. **Precedence order is important;** please ensure each set of Selected Repositories is ordered the same as its list below.
    >
    > -
    > Repository Key: `pypi-teamfruit-1`
    >
    > 1. `pypi-teamfruit-1-local`
    > 2. `pypi-teamfruit-2-local`
    > 3. `pypi-teamfruit-3-local`
    > 4. `pypi-mirror-local`
    >
    > -
    > Repository Key: `pypi-teamfruit-2`
    >
    > 1. `pypi-teamfruit-2-local`
    > 2. `pypi-teamfruit-3-local`
    > 3. `pypi-mirror-local`
    >
    > -
    > Repository Key: `pypi-teamfruit-3`
    >
    > 1. `pypi-teamfruit-3-local`
    > 2. `pypi-mirror-local`
    > 
    > -

    You now have a set of virtual shelves, each of which has visibility into all shelves above it *and* into the external package mirror.

    > These virtual repos are read–only. Artifacts must still be pushed into the lowest shelf of a *local* repo (e.g., `pypi-teamfruit-1-local`).

    > When dealing with a non-trivial example, please keep the artifact visibility guidelines in mind. More details can be found in the [Artifact Visibility Guidelines][wiki-artifact-visibility-guidelines] and [Configurable Collaboration Groups][wiki-configurable-collaboration-groups] sections.

- **Populate**

    Instead of [pulling in PyPI packages on-demand with a remote repo][wiki-create-a-remote-repo], it may be desirable to use a manually controlled and updated set of external packages.

    In this case, manually deploy any desired external packages to `pypi-mirror-local`.

    > For example—to deploy Requests, first download the package externally, then deploy it to Artifactory:
    >
    > *Admin → Deploy → __Choose File__*

    ![Artifact Deployer][screen-artif-deployer-1]

    > After clicking *Upload*, ensure that the following fields are set:
    >
    > - Target Repository: `pypi-mirror-local`
    > - Target Path: `python/requests/requests-1.1.0.tar.gz`

    ![Artifact Deployer][screen-artif-deployer-2]

    > After clicking *Deploy Artifact*, the package will be available at:
    >
    >```
    ><artifactory-base-url>/pypi-mirror-local/python/requests/requests-1.1.0.tar.gz
    >```

    Defend Against Fruit requires the following packages, and is known to work with the listed versions:

    - `distribute==0.6.34`
    - `nose==1.2.1`
    - `pkginfo==1.0b2`
    - `requests==1.1.0`
    - `teamcity-messages==1.6.4`
    - `CherryPy==3.2.4`
    - `pywin32==217`

    > Pip and distribute are installed into the virtual environment using virtualenv. When generating Artifactory build-info metadata, Defend Against Fruit leverages the Artifactory REST API to determine checksums for every dependency found by pip freeze. For this to work the same version of distribute used by virtualenv must be found in Artifactory. At present this is `distribute-0.6.34.tar.gz`.

# Learning from Python Garden

In order to demonstrate how Defend Against Fruit works, it may be useful to follow this example. Once complete, it will be easy to transition the knowledge and experience to your own project—a task which is handled in the [Applying Defend Against Fruit to a Custom Project][wiki-custom-project] section.

> For more details on the dependency relationships between Python Garden components, see the [Experiment with a Change to Python Garden][wiki-experiment-with-garden] section.

## Configuring Python Garden

Several steps are required to get this example set up.

- **Fork Defend Against Fruit**

    In this example, you'll be making a few changes to the [example area][demo-area] (also known as Python Garden). This is both a high–fidelity example and a happy–path integration test. Follow [this guide][fork-a-repo] for instructions on how to fork [Defend Against Fruit][code-repo].

- **Initialize Config Files**

    Upon cloning the newly–forked repo, take note of the following files:

        defend_against_fruit/examples/daf_pest/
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
    > Called by the downloaded bootstrapper to launch the building and testing of the package (*daf_pest*, in this case).

    > **`ci_config/virtualenv_requirements.txt`**
    >
    > Requirements to be installed by the downloaded bootstrapper into the virtualenv.

    > **`ci_config/virtualenv_util.cfg.template`**
    >
    > The boilerplate for a configuration file. You have two choices:
    >
    > 1. Copy `virtualenv_util.cfg.template` to `virtualenv_util.cfg` and edit the values appropriately.
    > 2. Use the `process_config_templates.py` script like so:
    >
    >   ```
    >   examples> set PYPI_SERVER_BASE=<...>
    >   examples> set PYPI_PUSH_USERNAME=<...>
    >   examples> set PYPI_PUSH_PASSWORD=<...>
    >   examples> python process_config_templates.py
    >   ```
    >
    >   > By using `process_config_templates.py` in our TeamCity build configurations, we avoid placing environment specific details in our publicly available code.

- **Create a TeamCity Build Configuration for Pest**

    First, you'll need a Build Agent on which a CI environment can run. (See [Setting up and Running Additional Build Agents][tc-configure-agent] for more details.)

    Next, you'll need a TeamCity Project under which the Build Configuration will be placed. Create a project named "Continuous Deployment Example Project". (See [Creating and Editing Projects][tc-create-project] for more details.)
    
    Finally, create a Build Configuration with the values below. (See [Creating New Build Configuration][tc-create-build-conf] for more details.)

    <!-- TODO: Add a high-level description of what to configure (as bullets) -->

    > **General Settings**
    >
    > - Name: "Python Garden: Pest"

    ![TeamCity Pest Config 1 - General Settings][screen-tc-pest-config-1]

    > **Version Control Settings**
    >
    > - VCS Root: *Click "Create and attach new VCS root", follow the instructions below.*
    > - Clean all files before build: Yes

    ![TeamCity Pest Config 2 - Version Control Settings][screen-tc-pest-config-2]

    > **Edit VCS Root**
    >
    > - Type of VCS: Git
    > - VCS Root Name: "Defend Against Fruit (Github)"
    > - Fetch URL: *URL to your forked Defend Against Fruit*
    > - Default Branch: master
    > - User Name Style: UserId (jsmith)
    > - Submodules: Checkout
    > - Authentication Method: Anonymous
    > - Convert line-endings to CRLF: Yes
    > - Path to Git: *Path to installed git.exe*
    > - Clean Policy: On Branch Change
    > - Clean Files Policy: All untracked files

    ![TeamCity Pest Config 2a - Edit VCS Root][screen-tc-pest-config-2a]

    > **Build Steps**
    >
    > Add two Command Line build steps:
    >
    > 1. Step Name: `process_config_templates`
    >    - Runner Type: Command Line
    >    - Run: Executable with parameters
    >    - Command executable: `python`
    >    - Command parameters: `process_config_templates.py`
    > 2. Step Name: `run ci`
    >    - Runner Type: Command Line
    >    - Execute step: Only if all previous steps were successful
    >    - Run: Executable with parameters
    >    - Command executable: `ci.bat`
    >    - Command parameters: `--publish`
    >
    > ![TeamCity Pest Config 3a - Build Step 1][screen-tc-pest-config-3a]
    >
    > ![TeamCity Pest Config 3b - Build Step 2][screen-tc-pest-config-3b]

    ![TeamCity Pest Config 3 - Build Steps][screen-tc-pest-config-3]

    > **Build Failure Conditions**
    >
    > The default options are appropriate here.

    ![TeamCity Pest Config 4 - Build Failure Conditions][screen-tc-pest-config-4]

    > <a id="wiki-tc-build-triggers"></a>**Build Triggers**
    >
    > Add the following VCS trigger rule so that this build configuration is executed when any files under `examples/daf_pest` are modified:
    >
    >```
    >-:.
    >+:examples/daf_pest/**
    >```

    ![TeamCity Pest Config 5 - Build Triggers][screen-tc-pest-config-5]

    > **Dependencies**
    >
    > Pest has no dependencies, although Fruit and Basket do, as we'll see later.

    ![TeamCity Pest Config 6 - Dependencies][screen-tc-pest-config-6]

    > **Build Parameters**
    >
    > The following environment variables must be defined:
    >
    > - `env.MAJOR_VERSION`
    > - `env.MINOR_VERSION`
    > - `env.PYPI_PUSH_PASSWORD` (Type: Password)
    > - `env.PYPI_PUSH_USERNAME`
    > - `env.PYPI_SERVER_BASE`

    ![TeamCity Pest Config 7 - Build Parameters][screen-tc-pest-config-7]

    > **Agent Requirements**
    >
    > By default, this build configuration can run on any agent. If you need it to run on a specific agent, add agent requirements here.

    ![TeamCity Pest Config 8 - Agent Requirements][screen-tc-pest-config-8]

- **Create a TeamCity Build Configuration for Fruit and Basket**

    Under the same project as Pest, create two new configurations: one for Fruit and one for Basket. These will demonstrate dependent builds.

    <a id="wiki-tc-snapshot-dependencies"></a>These will largely be the same as Pest, but with additional snapshot dependencies defined as follows:

    - Fruit depends on Pest
    - Basket depends on Fruit

    For example, here's a screenshot of Fruit's snapshot dependency on Pest.

    ![TeamCity Fruit Config 6 - Dependencies][screen-tc-fruit-config-6]

## Let's test it out!

At this point you should have at least these three build configurations in TeamCity:

- `Python Garden: Pest`
- `Python Garden: Fruit`
- `Python Garden: Basket`

![TeamCity Continuous Deployment Example - Main][screen-tc-cd-example-main]

Click the **Run** button on `Python Garden: Basket`. Because Basket depends on Fruit, which depends on Pest—you will see Pest run, followed by Fruit, followed by Basket.

## Experiment with a Change to Python Garden

Python Garden is a collection of the following three components:

- Pest
- Fruit
- Basket

Pest and Basket are single-module builds, while Fruit is a multi-module build. The dependency relationships are illustrated below.

<a id="wiki-python-garden-dependency-dia"></a>![Python Garden Dependency Graph][diagrams-garden-dependency-graph-png]

- [Visio Format][diagrams-garden-dependency-graph-vsd]

To demonstrate how a code change can [cascade to dependent build configurations][wiki-cascading-changes], we're going to add a new feature to Pest.

### Design a New Feature

The worm can currently only `crawl`. All that crawling makes him hungry, so we'll add an `eat` method. The method should take the name of the food to eat as a parameter.

### Add Unit Tests for Feature

In the spirit of test–driven development, we're going to write the test before we implement the functionality. For now, just place an `eat` method skeleton inside the Worm class (`worm.py`):

```python
def eat(self, food_name):
    pass
```

Next, write the test. In `tests/worm_test.py`, add the following method:

```python
def eat_test():
    my_worm = Worm()
    did_it_eat = my_worm.eat('apple')
    assert did_it_eat, 'Worm failed to eat'
```

Since we haven't implemented the feature yet, this new test should fail. At the top of the project directory, run the `ci` script and observe that the new test fails:

    defend_against_fruit\examples\daf_pest> ci
    (details omitted)

    .F
    ======================================================================
    FAIL: daf_pest.tests.worm_test.eat_test
    ----------------------------------------------------------------------
    Traceback (most recent call last):
      File "daf_pest\_python_virtualenv\lib\site-packages\nose\case.py", line 197, in runTest
        self.test(*self.arg)
      File "daf_pest\daf_pest\tests\worm_test.py", line 13, in eat_test
        assert did_it_eat, 'Worm failed to eat'
    AssertionError: Worm failed to eat
        <daf_pest.worm.Worm object at 0x02E38C30> = Worm()
        False = <daf_pest.worm.Worm object at 0x02E38C30>.eat('apple')
    >>  assert False, 'Worm failed to eat'


    ----------------------------------------------------------------------
    Ran 2 tests in 0.076s

    FAILED (failures=1)

The worm failed to eat! Time to help the hungry little guy out.

### Implement Feature

Implement the body of the `eat` method:

```python
def eat(self, food_name):
    be_happy_string = os.environ.get('BE_HAPPY', 'true')
    is_good_day = be_happy_string.lower().strip() == 'true'

    if is_good_day:
        print "Eating a delicious {}".format(food_name)
    else:
        print "I don't want to eat a horrible {} today".format(food_name)

    return is_good_day
```

Re–run the `ci` script and observe that all of the tests now pass:

    defend_against_fruit\examples\daf_pest> ci
    (details omitted)

    ..
    ----------------------------------------------------------------------
    Ran 2 tests in 0.074s

    OK

With the tests passing locally, it's time to push the changes and let TeamCity handle the rest.

### Test on Server

1. Ensure that none of the Python Garden build configurations are in a failed state. We don't want to compound any existing issues.
2. Push the new Pest code so that TeamCity notices it.
3. Observe that the Pest build configuration is automatically kicked off, and that it passes.
4. After Pest passes, observe that the Fruit build configuration is kicked off, and that it also passes.
5. After Fruit passes, observe that the Basket build configuration is kicked off, and that it also passes.

Take a look in Artifactory to see the newly–published builds and artifacts:

![Builds: Python Garden][screen-artif-garden-builds]

# Applying Defend Against Fruit to a Custom Project

To gain real benefit from Defend Against Fruit, you'll need to apply it to your own project. The steps are listed below, but all we're *really* doing is duplicating pieces of [Python Garden][demo-area].

- **Copy config files and scripts**

    The first step is to copy the config files and scripts found in a submodule of [Python Garden][demo-area] into your project.

    Which submodule? If your project consists of a *single* package, copy Pest's config files. If your project consists of *multiple* packages, copy Fruit's config files.

    Which config files? For a single–package project, copy the following:

        ci_config/
            ci_bootstrap.py
            ci_run.py
            virtualenv_requirements.txt
            virtualenv_util.cfg.template
        ci.bat

    For a multi–package project, *also* copy the `continuous_integration.py` script into each submodule.


- **Run config initializer**

    Follow the instructions under the [Learning from Python Garden][wiki-learning-from-python-garden] above to generate a config file pointing to your Artifactory instance.

- **Customize scripts**

    If your project consists of multiple packages, change the `submodule_order` in `ci_run.py` to list the submodule directories.

- **Test it out, already**

    Run the `ci` script at the root of your project and make sure it encounters no errors:

        > ci

    Then run `ci --publish` to ensure publishing to Artifactory works:

        > set BUILD_NAME=<...>
        > set MAJOR_VERSION=<...>
        > set MINOR_VERSION=<...>
        > set BUILD_NUMBER=<...>
        > ci --publish

    > Once you are done testing whether the build configuration is correct, please log into Artifactory and delete any artifacts published from your workstation.
    >
    > Aside from ad–hoc testing when modifying the build system, artifacts should only be published from the CI environment (i.e., TeamCity). This is because only the CI environment is guaranteed to be pristine.

- **Create a TeamCity Build Configuration**

    Just like we did in the [Learning from Python Garden][wiki-learning-from-python-garden] above, create a Build Configuration to spring into action upon changes to your project. Kick it off and watch your Python package get tested (if any tests are present), built, and pushed into Artifactory.

- **Deal with Cascading Dependencies**

    The CI environment must be made aware of the dependencies between projects. Ideally, this could be determined automatically from the dependency metadata, but that is not currently an option for Python code. Fortunately, TeamCity allows these dependencies to be manually specified via [snapshot dependencies][tc-snapshot-dependency].

    The snapshot dependencies in TeamCity correspond to the upstream–gazing eyeballs in the [diagram detailing how changes cascade through an integration environment][wiki-cascading-changes].

<!-- TODO: Promotion! -->


# Footnotes

## Why orgPath

Artifactory requires an "orgPath" in the path pattern. In the Java world, this would be something like `org/apache/commons`. Since this concept is not currently present in Python packages, we have opted to used a fixed orgPath of "python". For example, the full path to a *nose* package would be `<artifactory-server-base-url>/<repo-name>/python/nose/nose-1.3.0.tar.gz`.

## Repository Layout Configuration File

Artifactory seems to store its repository layouts in `etc/artifactory.config.latest.xml`. Adding the following layout to the repoLayouts section will make it appear in Artifactory, even in the open source version:

```xml
<repoLayout>
    <name>artifactory-pypi-default</name>
    <artifactPathPattern>[orgPath]/[module]/[archiveName&lt;\w+&gt;]-[baseRev](-[buildTag&lt;\w+&gt;])(-[pythonTag&lt;py\d+&gt;])(-[abiTag&lt;\w+&gt;])(-[platformTag&lt;\w+&gt;]).[ext]</artifactPathPattern>
    <distinctiveDescriptorPathPattern>false</distinctiveDescriptorPathPattern>
    <folderIntegrationRevisionRegExp>.*</folderIntegrationRevisionRegExp>
    <fileIntegrationRevisionRegExp>.*</fileIntegrationRevisionRegExp>
</repoLayout>
```

## Virtual Repo Example

To illustrate the concept of virtual repos, imagine Artifactory consisting of local repos populated in the following way:

> ```
> pypi-teamfruit-1-local/python/
>     daf_pest/
>         daf_pest-1.0.5.tar.gz
>         daf_pest-1.0.8.tar.gz
> ```
> 
> 
> ```
> pypi-teamfruit-2-local/python/
>     daf_pest/
>         daf_pest-1.0.7.tar.gz
> ```
> 
> 
> ```
> pypi-teamfruit-3-local/python/
>     daf_pest/
>         daf_pest-1.0.6.tar.gz
> ```
> 
> 
> ```
> pypi-mirror-local/python/
>     nose/
>         nose-1.2.1.tar.gz
>         nose-1.3.0.tar.gz
> ```

A virtual repo combining the above would appear like so:

> ```
> pypi-teamfruit-1/python/
>     daf_pest/
>         daf_pest-1.0.5.tar.gz
>         daf_pest-1.0.6.tar.gz
>         daf_pest-1.0.7.tar.gz
>         daf_pest-1.0.8.tar.gz
>     nose/
>         nose-1.2.1.tar.gz
>         nose-1.3.0.tar.gz
> ```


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

[tc-demo]: http://teamcity.jetbrains.com "TeamCity Demo Server"
[artif-demo]: http://repo.jfrog.org/artifactory "Artifactory Demo Server"

<!-- Reference Pages -->

[artif-repo-layouts]: http://wiki.jfrog.org/confluence/display/rtf/repository+layouts "Repository Layouts"
[artif-local-repos]: http://wiki.jfrog.org/confluence/display/RTF/Local+Repositories "Local Repositories"
[artif-virtual-repos]: http://wiki.jfrog.org/confluence/display/RTF/Virtual+Repositories "Virtual Repositories"
[artif-remote-repos]: http://wiki.jfrog.org/confluence/display/RTF/Remote+Repositories "Remote Repositories"
[artif-rest-api]: http://wiki.jfrog.org/confluence/display/RTF/Artifactory+REST+API "Artifactory REST API"
[artif-rest-api-build-promotion]: http://wiki.jfrog.org/confluence/display/RTF/Artifactory+REST+API#ArtifactoryRESTAPI-BuildPromotion "Artifactory REST API - Build Promotion"
[fork-a-repo]: https://help.github.com/articles/fork-a-repo "Fork A Repo"
[tc-build-conf]: http://confluence.jetbrains.com/display/TCD7/Build+Configuration "TeamCity Build Configuration"
[tc-snapshot-dependency]: http://confluence.jetbrains.com/display/TCD7/Dependent+Build#DependentBuild-SnapshotDependency "TeamCity: Snapshot Dependency"
[tc-configure-agent]: http://confluence.jetbrains.com/display/TCD7/Setting+up+and+Running+Additional+Build+Agents "TeamCity: Setting up and Running Additional Build Agents"
[tc-create-project]: http://confluence.jetbrains.com/display/TCD7/Creating+and+Editing+Projects "TeamCity: Creating and Editing Projects"
[tc-create-build-conf]: http://confluence.jetbrains.com/display/TCD7/Creating+and+Editing+Build+Configurations#CreatingandEditingBuildConfigurations-creatingNewBuildConfiguration "TeamCity: Creating New Build Configuration"

<!-- Related Code Repo Links -->

[code-repo]: https://github.com/teamfruit/defend_against_fruit "Defend Against Fruit"
[demo-area]: https://github.com/teamfruit/defend_against_fruit/tree/master/examples "Python Garden"
[integration-test-tool]: https://github.com/teamfruit/defend_against_fruit/blob/master/defend_against_fruit/daf_fruit_dist/daf_fruit_dist/integration_test_tool.py "integration_test_tool.py"

<!-- Documentation -->

[pip-docs]: http://www.pip-installer.org/en/latest/ "pip"
[easy-install-docs]: http://pythonhosted.org/distribute/easy_install.html "Easy Install"
[virtualenv-docs]: http://www.virtualenv.org/en/latest/ "virtualenv"
[git-docs]: http://git-scm.com/documentation "Git Documentation"

<!-- Internal Wiki Links -->

[wiki-promotion-theory]: https://github.com/teamfruit/defend_against_fruit/wiki#artifact-promotion-and-advanced-artifact-repository-features "Artifact Promotion and Advanced Artifact Repository Features"
[wiki-library-details]: https://github.com/teamfruit/defend_against_fruit/wiki#additional-details "Library Analogy - Additional Details"
[wiki-learning-from-python-garden]: https://github.com/teamfruit/defend_against_fruit/wiki/How-To#learning-from-python-garden "Learning from Python Garden"
[wiki-cascading-changes]: https://github.com/teamfruit/defend_against_fruit/wiki#how-changes-cascade-through-a-continuous-integration-environment "How Changes Cascade Through A Continuous Integration Environment"
[wiki-artif-repo-role]: https://github.com/teamfruit/defend_against_fruit/wiki#role-of-build-artifact-repository-in-continuous-deployment "Role of Build Artifact Repository in Continuous Deployment"
[wiki-promotion-affects-visibility]: https://github.com/teamfruit/defend_against_fruit/wiki#diagram-promotion-affects-visibility "Diagram: Promotion Affects Visibility"
[wiki-configurable-collaboration-groups]: https://github.com/teamfruit/defend_against_fruit/wiki#diagram-configurable-collaboration-groups "Diagram: Configurable Collaboration Groups"
[wiki-artifact-visibility-guidelines]: https://github.com/teamfruit/defend_against_fruit/wiki#artifact-visibility-guidelines "Artifact Visibility Guidelines"
[wiki-pypi-redirect]: https://github.com/teamfruit/defend_against_fruit/wiki/pypi_redirect "pypi_redirect"

<!-- Same-page links -->

[wiki-custom-project]: How-To#applying-defend-against-fruit-to-a-custom-project "Applying Defend Against Fruit to a Custom Project"
[wiki-experiment-with-garden]: How-To#experiment-with-a-change-to-python-garden "Experiment with a Change to Python Garden"
[wiki-create-a-remote-repo]: How-To#wiki-create-a-remote-repo "Create a Remote Repository"

<!-- Footnotes -->

[wiki-why-orgpath]: How-To#why-orgpath "Why orgPath"
[wiki-repo-layout-config-file]: How-To#repository-layout-configuration-file "Repository Layout Configuration File"
[wiki-virtual-repo-example]: How-To#virtual-repo-example "Virtual Repo Example"

<!-- Backlog -->

[backlog-15]: http://defendagainstfruit.myjetbrains.com/youtrack/issue/FRUIT-15 "Promotion: Build a proper promotion script"

<!-- Screenshots -->

[screen-artif-repo-layouts]: screenshots/ArtifactoryRepoLayouts.png "Artifactory Repository Layouts"
[screen-artif-repos]: screenshots/ArtifactoryRepos.png "Artifactory Repositories"
[screen-artif-deployer-1]: screenshots/ArtifactoryManualDeploy1.png "Artifact Deployer - Step 1"
[screen-artif-deployer-2]: screenshots/ArtifactoryManualDeploy2.png "Artifact Deployer - Step 2"
[screen-artif-garden-builds]: screenshots/ArtifactoryGardenBuilds.png "Builds: Python Garden"
[screen-tc-cd-example-main]: screenshots/TeamCityCDExampleMain.png "TeamCity Continuous Deployment Example - Main"
[screen-tc-pest-config-1]: screenshots/PestConfig1.png "TeamCity Pest Config 1 - General Settings"
[screen-tc-pest-config-2]: screenshots/PestConfig2.png "TeamCity Pest Config 2 - Version Control Settings"
[screen-tc-pest-config-2a]: screenshots/PestConfig2a.png "TeamCity Pest Config 2a - Edit VCS Root"
[screen-tc-pest-config-3]: screenshots/PestConfig3.png "TeamCity Pest Config 3 - Build Steps"
[screen-tc-pest-config-3a]: screenshots/PestConfig3a.png "TeamCity Pest Config 3a - Build Step 1"
[screen-tc-pest-config-3b]: screenshots/PestConfig3b.png "TeamCity Pest Config 3b - Build Step 2"
[screen-tc-pest-config-4]: screenshots/PestConfig4.png "TeamCity Pest Config 4 - Build Failure Conditions"
[screen-tc-pest-config-5]: screenshots/PestConfig5.png "TeamCity Pest Config 5 - Build Triggers"
[screen-tc-pest-config-6]: screenshots/PestConfig6.png "TeamCity Pest Config 6 - Dependencies"
[screen-tc-pest-config-7]: screenshots/PestConfig7.png "TeamCity Pest Config 7 - Build Parameters"
[screen-tc-pest-config-8]: screenshots/PestConfig8.png "TeamCity Pest Config 8 - Agent Requirements"
[screen-tc-fruit-config-6]: screenshots/FruitConfig6.png "TeamCity Fruit Config 6 - Dependencies"

<!-- Diagrams -->

[diagrams-how-to-components-png]: diagrams/HowToComponents.png "CI Component Topology and Vendor Choices"
[diagrams-how-to-components-pdf]: diagrams/HowToComponents.pdf "PDF: CI Component Topology and Vendor Choices"
[diagrams-how-to-components-vsd]: diagrams/HowToComponents.vsd "VSD: CI Component Topology and Vendor Choices"

[diagrams-garden-dependency-graph-png]: diagrams/PythonGardenDependencyGraph.png "Python Garden Dependency Graph"
[diagrams-garden-dependency-graph-vsd]: diagrams/PythonGardenDependencyGraph.vsd "VSD: Python Garden Dependency Graph"

<!-- Misc -->

[pypi-simple]: https://pypi.python.org/simple/ "Simple PyPI"


<!--------------
    Misc TODOs
---------------->

<!-- TODO: There is nowhere near enough focus on promotion in this guide. This is mainly because the details have yet to be ironed out. -->

<!--
Symbol Reference:

En dash: –
Em dash: —
Arrow: →
 -->