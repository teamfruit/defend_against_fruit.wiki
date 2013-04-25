# Overview
Defend Against Fruit is focused on providing a pragmatic continuous deployment style packaging system for Python. The current Python packaging systems do not properly account for the needs of effective continuous deployment. This package extends the Python tooling to add the missing pieces.

A big part of a continuous deployment style build system is a build artifact repository that supports build promotion in some fashion. We spent a couple weeks investigating CheeseShop and several other PyPI repository implementations and found all of them to be inadequate to our needs. With that in mind we decided to work out integration with one of the mature Maven derived artifact repository managers. Considering the need for build promotion and a custom "simple" PyPI layout our choices were [Nexus](http://www.sonatype.org/nexus) and [Artifactory](http://www.jfrog.com). In the end, Artifactory's custom layout support and better price point won the day.

It is our hope the lessons we have learned, the code, and the design patterns described here will encourage the Python community to improve the current Python build tooling. Nothing would make us happier than to quickly move back to a standard out of the box solution.

The documentation here is a work in progress. There are great number of documentation related stories high up on our backlog, so things should improve quickly. What we have so far mainly consists of a large number of diagrams with very little narrative. We felt it best to release the documentation we have now, and build on it rather than delay publishing any longer.

-----------
# Motivation Related Diagrams

## Simplified Continuous Integration Diagram
![Simplified CI Flow Diagram](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/SimplifiedCIFlow.png)

* [Visio Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/SimplifiedCIFlow.vsd)
* [PDF Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/SimplifiedCIFlow.pdf)

## Cascading Dependencies
![Cascading Dependencies Diagram](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/CascadingDependencies.png)

* [Visio Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/CascadingDependencies.vsd)
* [PDF Format](https://raw.github.com/wiki/teamfruit/defend_against_fruit/diagrams/CascadingDependencies.pdf)