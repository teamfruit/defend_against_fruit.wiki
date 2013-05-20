* Why do I have to click so many times to get to the How-To?

    >Because the current Python solutions are not even talking about many of the concepts involved. Remember our objective is to [impact the standard tooling and die](https://github.com/teamfruit/defend_against_fruit/wiki#please-make-this-project-obsolete), not replace it. 

* Doesn't Defend Against Fruit duplicate functionality already in [Tox](http://testrun.org/tox/latest/)?
    >Only somewhat; Tox and Defend Against Fruit are largely orthogonal. 

    >You can think of DaF has having three components:

    >1. bootstrapping of a virtualenv
    >2. scripts to make running the CI build (ci --publish) easy
    >3. integration with Artifactory (i.e., the ability to publish builds, promote builds, and pip install packages)

    >Tox (and some additional orchestration above it) could be made to replace the first component. The second and third components would work just fine from within Tox, as integration with a mature build artifact repository (such as Artifactory), is completely outside of the scope of Tox.

    >So why didn't we use Tox? Tox did not add any functionality *we needed* above and beyond the functionality provided by virtualenv. That being said, we think Tox is great!

* What does Defend Against Fruit do that [Buildbot](http://buildbot.net/) does not?
    >Buildbot is a highly scriptable continuous integration tool, in some ways not unlike [TeamCity](http://www.jetbrains.com/teamcity/), [Jenkins](http://jenkins-ci.org/), or [Bamboo](http://www.atlassian.com/software/bamboo/overview).
    
    >Defend Against Fruit is not a CI tool; it is a build tool that a CI tool will invoke.

* What is with the weird name?
    >We named the project after a Monty Python skit about self-defense from fruit. We knew this wasn't the best name, but we couldn't think of a better name at the time. In fact, we still don't.
    > * [Skit on YouTube](http://www.youtube.com/watch?v=piWCBOsJr-w)
    > * [Wikipedia entry](http://en.wikipedia.org/wiki/Self_Defence_Against_Fresh_Fruit)