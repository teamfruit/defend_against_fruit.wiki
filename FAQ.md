* Why do I have to click so many times to get to the How-To?

    >Because the current Python solutions are not even talking about many of the concepts involved. Remember our objective is to [impact the standard tooling and die](https://github.com/teamfruit/defend_against_fruit/wiki#please-make-this-project-obsolete), not replace it. 

* Doesn't Defend Against Fruit duplicate functionality already in [Tox](http://testrun.org/tox/latest/)?
    >Only somewhat. Tox and Defend Against Fruit are largely orthogonal. 
    
    >Tox is used to test a package using various python interpreters. The steps Tox takes are:
    >* Build the package outside of a virtualenv
    >* Enter each virtualenv specified and execute the tests within it

    >The virtualenv usage within Defend Against Fruit is only concerned with bootstrapping the build environment. You should still use Tox for running tests in multiple virtualenvs.

    >Integration with a mature build artifact repository such as Artifactory, is completely outside of the scope of Tox.