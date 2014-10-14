# Good News
Artifactory recently added support for PyPI repositories. 
[http://www.jfrog.com/confluence/display/RTF/PyPI+Repositories](http://www.jfrog.com/confluence/display/RTF/PyPI+Repositories)

# Overview
A big part of a continuous deployment style build system is a build artifact repository that supports build promotion in some fashion. We spent a couple weeks investigating CheeseShop and several other PyPI repository implementations, and found all of them to be inadequate to our needs. We decided to work out integration with one of the mature Maven-derived artifact repository managers instead. Considering the need for build promotion and a custom "simple" PyPI layout, our choices were [Nexus](http://www.sonatype.org/nexus) and [Artifactory](http://www.jfrog.com). In the end, Artifactory's custom layout support and better price point won the day.

<!-- Add list of PyPI repos looked at. -->

# Survey Results

There appear to be a plethora of choices for private PyPI servers, all of them inadequate for our needs. The Python Wiki has a partial list of PyPI implementations, available on the [PyPI Implementations](http://wiki.python.org/moin/PyPiImplementations) page.

We looked into everything listed below. In many cases, we installed the implementation on a Unix box as part of the investigation. Results below:

> We initially tried installing many of these on Windows and were severely beaten by installation difficulties for our blasphemy.

## PyPI (formerly CheeseShop)

- Main Link: [https://pypi.python.org/pypi](https://pypi.python.org/pypi)
- Source Link: [https://bitbucket.org/pypa/pypi](https://bitbucket.org/pypa/pypi)
- Simple Layout: Yes
- XML-RPC API: Yes
- Can Proxy Remote Repo: ?
- Promotion: No
- Note: Mature solution used for pypi.python.org


## Crate.io

- Main Link: [https://crate.io/](https://crate.io/)
- Source Link: [https://github.com/crateio/crate.io](https://github.com/crateio/crate.io)
- Simple Layout: Yes
- XML-RPC API: No
- Can Proxy Remote Repo: ?
- Promotion: No
- Note: Likely as mature as CheeseShop. Worth more research.
- Note: Will need Posgres
 
## devpi-server

- Main Link: [https://pypi.python.org/pypi/devpi-server](https://pypi.python.org/pypi/devpi-server)
- Presentation by Holger Krekel: [http://merlinux.eu/~hpk/pygrunn-keynote](http://merlinux.eu/~hpk/pygrunn-keynote)
- Holger Krekel's blog: [http://holgerkrekel.net/](http://holgerkrekel.net/)
- Note: Work Krekel is doing shows a lot of promise. Holger Krekel has been actively engaging with us and seems to be putting a lot of energy into making things better.

## PloneSoftwareCenter

- Link: [https://pypi.python.org/pypi/Products.PloneSoftwareCenter](https://pypi.python.org/pypi/Products.PloneSoftwareCenter)
- Simple Layout: Yes
- XML-RPC API: ?
- Can Proxy Remote Repo: ? (likely yes)
- Caching Proxy: ? (likely yes)
- Promotion: No
 

## ClueReleaseManager

- Link: [https://pypi.python.org/pypi/ClueReleaseManager](https://pypi.python.org/pypi/ClueReleaseManager)
- Simple Layout: Yes
- XML-RPC API: ? (Likely No)
- Can Proxy Remote Repo: ?
- Caching Proxy: ?
- Promotion: No
 

## Collective.EggProxy

- Link: [https://pypi.python.org/pypi/collective.eggproxy](https://pypi.python.org/pypi/collective.eggproxy)
- Simple Layout: Yes
- XML-RPC API: No
- Can Proxy Remote Repo: Yes
- Promotion: No
 

## PyPiCache

- Link: [https://pypicache.readthedocs.org/en/latest/](https://pypicache.readthedocs.org/en/latest/)
- Simple Layout: Yes
- XML-RPC API: No
- Can Proxy Remote Repo: Yes
- Caching Proxy: Yes
- Promotion: No
- Note: Had trouble with Windows installation
 

## DjangoPyPI (formerly Chishop)

- Link: [https://github.com/benliles/djangopypi](https://github.com/benliles/djangopypi)
- Simple Layout: Yes
- XML-RPC API: ? (Likely partial similar to DjangoPyPI2)
- Can Proxy Remote Repo: ?
- Promotion: No
 

## DjangoPyPI2 (fork of DjangoPyPI)

- Link: [https://djangopypi2.readthedocs.org/en/latest/](https://djangopypi2.readthedocs.org/en/latest/)
- Simple Layout: Yes
- XML-RPC API: Partially
    - supports: (list_packages, package_releases, release_urls, release_data)
    - unimplemented: (search, changelog, ratings)
- Can Proxy Remote Repo: ?
- Promotion: No
 

## PyPiServer

- Link: [https://pypi.python.org/pypi/pypiserver/](https://pypi.python.org/pypi/pypiserver/)
- Simple Layout: Yes
- XML-RPC API: No
- Can Proxy Remote Repo: Yes
- Caching Proxy: ? (likely No)
- Promotion: No
- Note: Trial did proxy but didn't seem to cache from reading docs. Might be a setting thing.
 

## BasketWeaver

- Link: [https://pypi.python.org/pypi/basketweaver/](https://pypi.python.org/pypi/basketweaver/)
- Note: Just creates a directory in simple format. Not really a repository manager.

# Relevant Links

Other related links around PyPI repos:

* [http://guide.python-distribute.org/contributing.html#pypi-info](http://guide.python-distribute.org/contributing.html#pypi-info)
* [http://brandonkonkle.com/blog/2010/mar/25/creating-personal-pypi-chishop/](http://brandonkonkle.com/blog/2010/mar/25/creating-personal-pypi-chishop/)