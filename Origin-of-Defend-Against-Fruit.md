# Origin of Defend Against Fruit effort

The initial objective of the Defend Against Fruit effort begin with the simple goal of establishing an in-house
PyPI server, as part of an overall build system strategy. This was done in support of a company that 
mass produces physical widgets with embedded firmware. 

In the target environment, continuous deployment translates to creating production-ready release candidates
that can be delivered to the widget factory whenever desired. Any release candidate must be fully traceable
back to the code and the automated tests used to produce and validate it.


>Aside: A web environment would benefit from a solution for hot production rolls, variant testing, operations tooling, and other complexities. None of these are relevant to mass producing widgets with embedded firmware. In contrast, the build system, continuous integration server, and build artifact repository features typical of a web-focused continuous deployment solution turn out to be just as applicable to embedded firmware development.

## Continuous Deployment Absent in Python Ecosystem

Most of the tooling necessary to automate continuous deployment in Python was available off the shelf. 
Unfortunately, a few critical gaps remained in the Python build and package tooling. Although we had
no interest in spending several months extending Python build systems, doing so was better than
living without the desired functionality.

As we got deeper into the issue, it became increasingly evident the Python community has not
given much consideration to the needs of continuous deployment.
In other language eco-systems, continuous deployment tooling is largely a solved problem.
Most Java developers are using Maven or Gradle as their build system; Jenkins, TeamCity, or Bamboo as a
continuous integration server; and Nexus or Artifactory as an artifact repository. With these pieces,
an experienced engineer can frequently implement the build system components of continuous deployment
with a few days of configuration effort. The .NET crowd can do the same by making use of 
MSBuild, TFS, and NuGet. 

The Python tooling doesn't benefit from the same level of investment that Java and .NET can claim, so
it isn't fair to expect a comparable level of platform maturity. What surprised us was not so
much the current state of affairs, as the lack of discussion on the topic. We spent a significant amount of
time Googling, reading various Python build system documentation, and searching Python mailing lists 
such as distutils-sig looking for guidance. After all that research, we never found anything in which
the needs of continuous deployment were even mentioned. Hopefully this project will change that.