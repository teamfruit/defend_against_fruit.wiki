# Overview
Defend Against Fruit is focused on providing a pragmatic continuous deployment style build system for Python. The current Python build systems do not properly account for the needs of effective continuous deployment. This package extends the Python tooling to add the missing pieces.

A big part of a continuous deployment style build system is a build artifact repository that supports build promotion in some fashion. We spent a couple weeks investigating CheeseShop and several other PyPI repository implementations and found all of them to be inadequate to our needs. With that in mind we decided to work out integration with one of the mature Maven derived artifact repository managers. Considering the need for build promotion and a custom "simple" PyPI layout our choices were [Nexus](http://www.sonatype.org/nexus) and [Artifactory](http://www.jfrog.com). In the end, Artifactory's custom layout support and better price point won the day.

It is our hope the lessons we have learned, the code, and the design patterns described here will encourage the Python community to improve the current Python build tooling. Nothing would make us happier than to quickly move back to a standard out of the box solution.

The documentation here is a work in progress. There are great number of documentation related stories high up on our backlog, so things should improve quickly. What we have so far mainly consists of a large number of diagrams with very little narrative. We felt it best to release the documentation we have now, and build on it, rather than delay publishing any longer.

# Fast-Feedback is Critical

The primary goal of a continuous integration and deployment system is to minimize the time between making a code change
and validating the change. To make this ideal a practical reality frequently requires a significant amount of
automation, but this is just an implementation detail. The technology to achieve fast feedback
will evolve, but the goal will remain constant.

## Fast feedback in the Agile Literature

Just to drive the point home, here a couple examples from the Agile literature around the need for fast-feedback.

* "*Respond to change* over following a plan" in the [Agile Manifest](http://agilemanifesto.org/)

* In Chapter 4 of ["The Principles of Product Development Flow: Second Generation Lean Product Development"](http://www.amazon.com/The-Principles-Product-Development-Flow/dp/1935401009),
Donald Reinertsen puts forth his 15th principle "*The Principle of Iteration Speed: It is usually better to
improve iteration speed than defect rate*". He details how halving the iteration length while maintaining 
a 2 percent defect rate is 25 times better than halving the defect rate to a 1 percent defect rate. Reinertsen
is talking about defects in terms of product features, but the concept is the same and just as
applicable to the build system feedback cycle.


## Continuous Deployment Tooling

Within the Agile community, the term continous deployment is generally associated with the practice of routinely delivering
working completed features to production as soon as possible. The idea is learn whether a feature was a good idea or
a bad one as soon as possible by showing it to actual users. The team can then pivot based on what was learned.

When discussing this practice, it is important to emphasize that continuous deployment is a behavior not
a tool. That said, most teams implementing continuous deployment make use of sophisticated build tooling, 
deployment tooling, architectural design patterns, and cross-functional teams with operations expertise
to lower the friction of practicing continuous deployment. Even if a team stops short of a complete
continuous deployment implementation, many of the practices and tooling improvements remain valuable.

As a team implements continuous deployment the boundaries between their build systems, continuous integration servers,
and deployment tooling start to get a bit muddy. Each individual component remains distinct but the requirements
become a bit interdependent.


## Origin of Defend Against Fruit effort

The initial objective of the Defend Against Fruit effort begin with the simple goal of establishing an in-house
PyPI server for storing in-house Python libraries as part of an overall build system strategy. This was done in
support of a company that builds physical widgets with embedded firmware. In this context, continuous deployment at
a tooling level means creating production ready release candidates that can be delivered to the widget factory 
whenever desired. Any release candidate must be fully traceable back to the code and automated tests used to 
produce and validate it.

Most of the tooling necessary to automate continuous deployment in Python was available off the shelf. 
Unfortunately, a few critical gaps remained in the Python build and package tooling. Although we had
no real interest in spending several months extending Python build systems, doing so was better than
living without the desired functionality.

## Continuous Deployment Neglected by Python Eco-System

As we got deeper into the issue, it became increasingly evident the Python community has not
historically given much consideration to the needs of continuous deployment. Interestingly,
in other language eco-systems continuous deployment tooling is largely a solved problem.
Most Java developers are using Maven or Gradle for their build system; Jenkins, TeamCity, Bamboo as a
continuous integration server; and Nexus or Artifactory as an artifact repository. With these pieces
an experienced engineer can frequently implement the build system components of continuous deployment
with a few days of configuration effort. The .NET crowd can do the same by making use of 
MSBuild, TFS, and NuGet. 

The Python tooling doesn't have the benefit of the same level of investment Java and .NET can claim, so
it isn't fair to expect a comparable level of platform maturity. What surprised us was not so
much the current state of affairs, as the lack of dicussion on the topic. We spent a significant amount of
time Googling, reading various Python build system documentation, and searching Python mailing lists 
such as distutils-sig looking for guidance. After all that research, we never found anything in which
the needs of continuous deployment were even mentioned. Hopefully this project will change that.


-----------
# Motivation Related Diagrams

## Simplified Continuous Integration Diagram
![Simplified CI Flow Diagram](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/SimplifiedCIFlow.png)

* [Visio Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/SimplifiedCIFlow.vsd)
* [PDF Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/SimplifiedCIFlow.pdf)

#### Desired Binary Artifact Repository Attributes
* simplifies sharing of libraries
* maintains traceability
* good usability
* supported by tool-chain
* minimizes maintenance costs

## Cascading Dependencies
![Cascading Dependencies Diagram](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/CascadingDependencies.png)

* [Visio Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/CascadingDependencies.vsd)
* [PDF Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/CascadingDependencies.pdf)

## Library Analogy
![Library Analogy Diagram](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/LibraryAnalogy.png)

* [Visio Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/LibraryAnalogy.vsd)
* [PDF Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/LibraryAnalogy.pdf)

#### Book Publishing Analogy
Our design for build artifact management is fairly close to library management of physical books. The following illustration shows the analogous pairs of processes in each in the hopes of making it easier to understand our design.

Processes and actors in the physical realm are labeled in black with their analogous build artifact management design pairing labeled in red.

The concept of promoting build artifacts to higher level repositories as they successfully pass through a gauntlet of tests slightly strains the analogy with a physical library. For that part just do what Mr. Rogers would do and pretend to visit the land of make believe.

#### Key Technical Points

* Source control systems such as ClearCase, Subversion and Git are optimized for managing changes to text files.
* Build artifact repositories such as Artifactory are optimized for managing binary files such flash images, shared object libraries, source zip files, and the like.
* A command line build is expected to obtain source code library dependencies by accessing a build artifact repository.
* A command line build should be capable of publishing to a build artifact repository.
* Every build should have the potential to become a release artifact.
* Since every build has the potential to become a release artifact, every build should have full traceability.
* Virtual repository indices can be amalgamated from any set of other indices with a specified precedence order.
* Please respect sub-system and organizational boundaries when deciding whether to allow a given set of code to leverage build artifacts from lower promotion levels.
* No artifact should be prompted above the promotion level of any of its dependencies.
* Support for code reuse at the build artifact level makes it possible to maintain a single source of truth without resorting to complex source code branch management techniques. 
* Although only 3 levels of promotion are shown, every significant milestone a build artifact successfully passes will typically correspond to a promotion level.
* Builds that produce multiple artifacts should ensure all artifacts are published atomically.

## Polyglot Build System with Build Artifact Repository Diagram
![Polyglot Build System with Build Artifact Repository Diagram](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/PolyglotBuildSystem.png)

* [Visio Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/PolyglotBuildSystem.vsd)
* [PDF Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/PolyglotBuildSystem.pdf)

#### When in Rome, do as the Romans do.
Each development language/compiler choice tends to come with its own ecosystem. Rather than spend a lot of energy forcing everything into a single ecosystem it is frequently more practical to allow each tool-chain to be somewhat independent.

Having a single build system that worked perfectly in every ecosystem with zero maintenance effort would be ideal, but that is not the world we live in. In practice one must balance the benefits of a limited number of ecosystems against the benefits of leveraging the pre-existing tooling native to each respective ecosystem.

#### Good Repository Manager Candidates

* Artifactory
* Nexus

#### Important Considerations

* Try to use a single repository manager for all layouts to help minimize total cost of ownership. Artifactory and Nexus have some level of support for multiple layouts.

#### Terminology Definitions

The PDF version of this diagram has a couple pages of terminology definitions that may help you better follow this diagram. 

# See Also
* [Frequent Integration Minimizes Risk](https://github.com/teamfruit/defend_against_fruit/wiki/Frequent-Integration-Minimizes-Risk)
* [Tooling Demands and Code Complexity](https://github.com/teamfruit/defend_against_fruit/wiki/Tooling-Demands-and-Code-Complexity)
* [Issue Tracking in YouTrack](https://github.com/teamfruit/defend_against_fruit/wiki/Issue-Tracking-in-YouTrack)
* [Definition of Done](https://github.com/teamfruit/defend_against_fruit/wiki/Definition-of-Done)
* [Apache Public License V2](https://github.com/teamfruit/defend_against_fruit/wiki/Apache-Public-License-V2)
* [Firewall Issues](https://github.com/teamfruit/defend_against_fruit/wiki/Firewall-Issues)
* [Monty Python Defend Against Fruit Skit](http://www.youtube.com/watch?v=piWCBOsJr-w)