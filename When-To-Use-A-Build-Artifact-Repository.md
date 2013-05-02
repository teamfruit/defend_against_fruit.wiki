# When to use a Build Artifact Repository

An in-house build artifact repository such as Artifactory, Nexus or CheeseShop takes effort to setup and maintain, so
why have one? It turns out that in simple circumstances you probably shouldn't bother with the overhead, but in complex
environments an artifact repository is critical to maintaining order and agility.

## Consider Componentization Requirements

Good software design typically focuses on clean well factored loosely coupled systems. In object oriented languages
many of these principles are covered by the [SOLID][SOLID_REF] acronym.
Related (cohesive) functionality is typically grouped together via some mechanism. 


If a related set of functionality is only used by a single code-base, using something as simple as namespace separation
is frequently sufficient. For example, you can place all math related Python modules into a "math" subdirectory.
Usage code needs nothing more than to use an appropriate import line: "from math.money import Money"
This is not sufficient to avoid circular dependencies between the library namespace and the usage code, but otherwise
it does a decent job of grouping related functionality.

As soon as you have more than one codebase that needs access to the same common functionality, breaking off the common
code into its own library has a large number of advantages. Advantages of a separate library include:

* Avoids duplication of code and maintenance effort ([DRY principle](http://en.wikipedia.org/wiki/DRY_principle))
* Helps to avoid circular dependencies
* Allows usage code to selectively specify which version of the library it depends upon. This in turn allows different
subsystems that use the library to have independent release cadences. This helps to support loose coupling at
an organizational level.

### Why not use source control features instead of an artifact repository?

If you have experience using complex source control features to weave together a single amalgamated code-base, then you
may wonder why you should be sharing libraries in binary format. For example, many developers experienced with ClearCase
are experienced using fancy config specs to make this possible. Similar techniques are possible by making use of
SVN externals or Git submodules.

One problem with this approach is you inevitably end up with multiple long-lived branches of the library.
For every library branch you merge a change into, you must re-validate the change. In other words you
must duplicate effort. If your focused on taking any changes completely to done, this involves a lot
more than just merging and ensuring the code compiles.

Another problem is this approach doesn't do anything to cut down on the time required to compile and execute
automated tests. For a small code-base this may not be a concern, but with a large enough code-base
you can quickly get into builds that take several hours of run-time. As has already been discussed fast-feedback
is a very big deal and is neglected at your own peril.

>Aside: Apologies to any reader who won't be able to sleep at night after seeing ClearCase mentioned.


### An artifact repository makes sharing libraries easy

An artifact repository makes it possible to completely automate the distribution and consumption of shared libraries.
A typical sequence for manually updating a library is as follows:

	* Step 1: A developer builds and tests the library. (This step may even be done by a continuous integration server.)
	* Step 2: Drop the library on a team owned share drive or similar commonly accessible location.
	* Step 3: Every developer of the usage code manually deploys the library to their workstation.
	* Step 4: Every developer of the usage code builds and tests the usage code.

A build system which leverages an artifact repository simply does this sharing in a way that is conducive to automation.
Sharing in an automated fashion may seem like a trivial technical detail, but in practice the amount of time saved
is tremendous. Sophisticated automated library management ensures it remains quick and easy to make an upstream library
change and quickly leverage that change in a downstream code-base. This goes back to keeping your feedback loops
as tight as possible (low cycle times).

### Why not use CI Server features to share libraries

Some continuous integration servers have the ability to pass artifacts from one build configuration
down to dependent build configurations. As example take a look at 
[TeamCity's build artifact management features](http://confluence.jetbrains.com/display/TCD7/Build+Artifact).
In simple circumstances this can be an effective low overhead approach for sharing libraries. 
At scale it starts to break-down. Deficiencies of this approach include:

* Lack of transitive dependency support
* Dependency specifications are not co-managed with source code
* Inability to easily depend upon library versions other than the most recent version 

If you only have one or two libraries that are co-developed and released, using the CI server build artifact features
may be a good choice. For larger scale code-bases, the advantages of a proper build artifact repository will
easily compensate for the overhead incurred to maintain one.

[SOLID_REF]: http://en.wikipedia.org/wiki/SOLID_(object-oriented_design)