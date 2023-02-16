JDT/Core is the Java infrastructure of the Java IDE. It includes:

  - An incremental Java compiler. Implemented as an Eclipse builder, it
    is based on technology evolved from VisualAge for Java compiler. In
    particular, it allows to run and debug code which still contains
    unresolved errors.
  - A Java Model that provides API for navigating the Java element tree.
    The Java element tree defines a Java centric view of a project. It
    surfaces elements like package fragments, compilation units, binary
    classes, types, methods, fields.
  - A Java Document Model providing API for manipulating a structured
    Java source document.
  - Code assist and code select support.
  - An index based search infrastructure that is used for searching,
    code assist, type hierarchy computation, and refactoring. The Java
    search engine can accurately find precise matches either in sources
    or binaries.
  - Evaluation support either in a scrapbook page or a debugger context.
  - Source code formatter.

The JDT/Core infrastructure has no built-in JDK version dependencies, it
also does not depend on any particular Java UI and can be run headless.

## Links

  - [JDT Wiki Page](Home "wikilink")
  - [JDT Core Committer FAQ](JDT-Core-Committer-FAQ "wikilink")
  - [JDT Core Programmer Guide](JDT-Core-Programmer-Guide "wikilink")
      - [A Hitchhiker's Guide to
        ECJ](ECJ "wikilink")
  - [JDT/FAQ](FAQ "wikilink")
  - [JDT Core on
    github](https://github.com/eclipse-jdt/eclipse.jdt.core)

## Subpages

[JDT Core/Null Analysis](Null-Analysis)\
[JDT Core/Null Analysis/Null Contracts](Null-Contracts)\
[JDT Core/Null Analysis/Options](Options)\
[JDT Core/Null Analysis/Adopting Null Annotations](Adopting-Null-Annotations)\
[JDT Core/Null Analysis/External Annotations](External-Annotations)\
[JDT Core/Plan/4.8](4.8)\
[JDT Core/Plan/4.8/JEP323](4.8/JEP323)\
[JDT Core/Plan/4.8/JEP286](4.8/JEP286)\
[JDT Core/Plan/4.8/JEP325](4.8/JEP325)\
[JDT Core/Plan/4.9](4.9)\
[JDT Core/Plan/4.10](4.10)\
[JDT Core/Plan/Java](Java)\
[JDT Core/Java7](Java7)\
[JDT Core/Java8](Java8)\
[JDT Core/Java9](Java9)

[Category:Eclipse_Project](https://wiki.eclipse.org/Category:Eclipse_Project "wikilink")
