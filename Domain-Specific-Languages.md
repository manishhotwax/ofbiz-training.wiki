###**Domain-Specific Languages**

A Domain Specific Language is a programming language with a higher level of abstraction optimized for a specific class of problems. A DSL uses the concepts and rules from the field or domain.

**How are Domain Specific Languages different from "real" programming languages**
A Domain-specific language is usually less complex than a general-purpose language, such as Java, C, or Ruby. Generally, DSLs are developed in close coordination with the experts in the field for which the DSL is being designed. In many cases, DSLs are intended to be used not by software people, but instead by non-programmers who are fluent in the domain the DSL addresses.

###**Domain-Specific Languages? Why should I care?**

Using DSLs can reap a multitude of benefits. The most obvious benefit of using DSLs is that, once you've got a language and a transformation engine, your work in the particular aspect of software development covered by the DSL becomes much more efficient, simply because you don't have to do the grunt work manually. If you are generating source code from your DSL program (as opposed to interpreting it) you can use nice, domain-specific abstractions without paying any runtime overhead, because the generator, just like a compiler, can remove the abstractions and generate efficient code.

###**Artifact generation**

You can generate and customize artifacts created from the model.
You can run mdmgen.xml as an ANT script, which allows you to select which targets to build.

To generate code from the module model editor:

Run the ANT build process from within the model editor by clicking Generate implementation or clicking Generate Code... on the menu. This runs the ANT build script mdmgen.xml with the default target.

Specifying build targets and running a build:

To specify a build target and run the build, take the following steps:

Procedure:

1. Click the mdmgen.xml file in Project Explorer.
2. Right-click and click Run as > ANT Build.
3. Click Run on the JRE tab at Runtime JRE in the same JRE as the workspace
4. Click the build targets on the Targets tab.
5. Click Run.
6. The selected targets in mdmgen.xml are built.