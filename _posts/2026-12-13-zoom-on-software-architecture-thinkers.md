---
layout: post
title: "Zoom on software architecture thinkers"
date: 2026-12-13
tags : Architecture Design Softwareengineering Cleancode Refactoring Patterns Ddd Microservices Distributed Java Jvm Language Devops Staffengineer Martinfowler Book Blog Conference Zoomon
---

The idea is to build a true **intellectual library of software engineering**: the people who created concepts, changed the way we design software, invented languages or built remarkable systems.

I deliberately keep thinkers apart from mere technical influencers. Some are no longer in the news, but their work remains fundamental for an architect, a Staff or Principal Engineer, or a CTO.

⭐ marks the ones to know first. Resources are mostly in English. The order is thematic, not a ranking of importance.

Par le menu
* Software and application architecture
* Software design, complexity and code quality
* Domain-Driven Design and business modeling
* Microservices, distributed systems and data architectures
* Java, the JVM and its ecosystem
* Language creators and paradigm thinkers
* Creators of remarkable technologies and products
* Software engineering, DevOps and operational excellence
* Architecture, organization and technical leadership
* Founding fathers and historical figures
* and to go further: a selection of 25, blogs, books, conferences, thinkers to confront

## Software and application architecture

The heart of the matter: those who think about the structure of applications, their maintainability, their evolution and the architectural trade-offs.

* ⭐ **Martin Fowler** : probably the most cross-cutting reference: refactoring, enterprise architecture, microservices, technical debt and software evolution. [https://martinfowler.com/](https://martinfowler.com/) · [archive](https://web.archive.org/web/20261211111320/https://martinfowler.com/)
* ⭐ **Robert C. Martin (Uncle Bob)** : SOLID, Clean Code, Clean Architecture, and a domain independent of frameworks. [https://blog.cleancoder.com/](https://blog.cleancoder.com/) · [archive](https://web.archive.org/web/20261101170930/https://blog.cleancoder.com/)
* ⭐ **Mark Richards** : architecture styles, their characteristics and the trade-offs between solutions. [https://www.developertoarchitect.com/](https://www.developertoarchitect.com/) · [archive](https://web.archive.org/web/20261102232954/https://www.developertoarchitect.com/)
* ⭐ **Neal Ford** : evolutionary architecture, architecture fitness functions, hard architectural decisions. [https://nealford.com/](https://nealford.com/) · [archive](https://web.archive.org/web/20261211102002/https://nealford.com/)
* ⭐ **Gregor Hohpe** : links technical architecture to business strategy, integration and decision making. [https://architectelevator.com/](https://architectelevator.com/) · [archive](https://web.archive.org/web/20261129133301/https://architectelevator.com/)
* ⭐ **Simon Brown** : creator of the C4 model, to learn how to draw and communicate an architecture. [https://c4model.com/](https://c4model.com/) · [archive](https://web.archive.org/web/20261211003704/https://c4model.com/)
* ⭐ **Grady Booch** : pioneer of object-oriented design and co-creator of UML, with a very broad historical view of software architecture. [https://www.booch.com/](https://www.booch.com/) · [archive](https://web.archive.org/web/20260810231251/https://www.booch.com/)
* ⭐ **Alistair Cockburn** : creator of the hexagonal architecture (Ports and Adapters), which isolates the business from the infrastructure. [https://alistair.cockburn.us/hexagonal-architecture](https://alistair.cockburn.us/hexagonal-architecture) · [archive](https://web.archive.org/web/20261209152457/https://alistair.cockburn.us/hexagonal-architecture)
* **Rebecca Parsons** : evolutionary architecture, technical governance and the adaptation of systems. *Building Evolutionary Architectures*
* **Michael Nygard** : how to design software that survives real production conditions. [https://www.michaelnygard.com/](https://www.michaelnygard.com/) · [archive](https://web.archive.org/web/20261016202544/https://www.michaelnygard.com/) · *Release It!*
* **Philippe Kruchten** : author of the 4+1 view model, and an important voice on technical debt. [https://philippe.kruchten.com/](https://philippe.kruchten.com/) · [archive](https://web.archive.org/web/20260725224708/https://philippe.kruchten.com/)
* **Len Bass** : the academic reference on quality attributes and the methodical evaluation of architectures. *Software Architecture in Practice*
* **Gernot Starke** : co-creator of arc42, a pragmatic way to document architectures. [https://arc42.org/](https://arc42.org/) · [archive](https://web.archive.org/web/20261125040641/https://arc42.org/)
* **George Fairbanks** : architecture in proportion to real risks rather than systematic over-design. [https://www.georgefairbanks.com/](https://www.georgefairbanks.com/) · [archive](https://web.archive.org/web/20260831190227/https://www.georgefairbanks.com/)
* **Andrew Harmel-Law** : decentralized architecture decisions and the Advice Process. *Facilitating Software Architecture*
* **Gregor Kiczales** : pioneer of aspect-oriented programming (AOP), to understand cross-cutting concerns. Academic papers · AspectJ

Fowler, Ford and Richards are a very good entry point to see architecture as a discipline of decision and evolution, rather than a collection of diagrams and patterns.

## Software design, complexity and code quality

The thinkers of design at the scale of classes, modules, interfaces and abstractions.

* ⭐ **John Ousterhout** : a remarkable reflection on complexity, abstractions and deep modules, sometimes against Clean Code. [https://web.stanford.edu/~ouster/](https://web.stanford.edu/~ouster/) · [archive](https://web.archive.org/web/20261120025731/https://web.stanford.edu/~ouster/) · *A Philosophy of Software Design*
* ⭐ **Kent Beck** : creator of Extreme Programming, pioneer of TDD and incremental design. [https://kentbeck.com/](https://kentbeck.com/) · [archive](https://web.archive.org/web/20261026113348/https://kentbeck.com/) · *Tidy First?*
* ⭐ **Erich Gamma** : Gang of Four, co-creator of JUnit, key actor of Eclipse and VS Code. *Design Patterns*
* **Ralph Johnson** : Gang of Four, thinker of frameworks, reuse and patterns. *Design Patterns*
* **Richard Helm** : Gang of Four, helped formalize object-oriented patterns. *Design Patterns*
* **John Vlissides** : Gang of Four, helped shape the modern vocabulary of software design. *Design Patterns*
* ⭐ **Ward Cunningham** : behind the technical debt metaphor, the first wiki and CRC cards. [https://wiki.c2.com/](https://wiki.c2.com/) · [archive](https://web.archive.org/web/20261209104502/https://wiki.c2.com/)
* ⭐ **David Parnas** : father of information hiding and of modern modularity. *On the Criteria To Be Used in Decomposing Systems into Modules*
* **Rebecca Wirfs-Brock** : creator of Responsibility-Driven Design: objects seen through their responsibilities and collaborations. [https://wirfs-brock.com/](https://wirfs-brock.com/) · [archive](https://web.archive.org/web/20261009120420/https://wirfs-brock.com/)
* **Bertrand Meyer** : creator of Eiffel and Design by Contract, also linked to the open/closed principle. [https://bertrandmeyer.com/](https://bertrandmeyer.com/) · [archive](https://web.archive.org/web/20261207092008/https://bertrandmeyer.com/)
* ⭐ **Michael Feathers** : the reference to understand, test and progressively transform legacy systems. *Working Effectively with Legacy Code*
* **Kevlin Henney** : simplicity, readability and the contradictions between some development practices. *97 Things Every Programmer Should Know* · GOTO talks
* **Steve McConnell** : one of the most complete books on the professional construction of software. *Code Complete*
* **Andy Hunt** : pragmatism, continuous learning and adaptability of the developer. *The Pragmatic Programmer*
* **Dave Thomas** : co-author of The Pragmatic Programmer, with the DRY principle. [https://pragdave.me/](https://pragdave.me/) · [archive](https://web.archive.org/web/20240405055502/https://pragdave.me/)
* **Sandi Metz** : a great teacher on coupling, composition, dependencies and wrong abstractions. [https://sandimetz.com/](https://sandimetz.com/) · [archive](https://web.archive.org/web/20261113203006/https://sandimetz.com/)
* **Ron Jeffries** : founding figure of Extreme Programming, advocate of simplicity and incremental development. [https://ronjeffries.com/](https://ronjeffries.com/) · [archive](https://web.archive.org/web/20261204075144/https://ronjeffries.com/)

To confront: Uncle Bob, John Ousterhout, Kent Beck, David Parnas and Rich Hickey. They do not always share the same idea of what good software is, and that is exactly what makes reading them worthwhile.

## Domain-Driven Design and business modeling

To structure software around its business domain rather than around its technical stack.

* ⭐ **Eric Evans** : creator of DDD: bounded context, ubiquitous language, aggregate, context mapping. His DDD Reference, a summary of the concepts, is free. [https://www.domainlanguage.com/ddd/](https://www.domainlanguage.com/ddd/) · [archive](https://web.archive.org/web/20261208082134/https://www.domainlanguage.com/ddd/)
* ⭐ **Vaughn Vernon** : extends the work of Evans with the concrete implementation of DDD. *Implementing Domain-Driven Design*
* ⭐ **Vlad Khononov** : a modern reflection on DDD, coupling, complexity and the boundaries of systems. [https://vladikk.com/](https://vladikk.com/) · [archive](https://web.archive.org/web/20260612210116/https://vladikk.com/) · *Balancing Coupling in Software Design*
* ⭐ **Greg Young** : central figure of CQRS and Event Sourcing, to understand separate read and write models. Talks · *CQRS Documents*
* **Udi Dahan** : event-driven systems, service boundaries and business consistency. [https://udidahan.com/](https://udidahan.com/) · [archive](https://web.archive.org/web/20261114101222/https://udidahan.com/)
* **Alberto Brandolini** : creator of EventStorming, a collaborative way to discover and model a business domain. [https://www.eventstorming.com/](https://www.eventstorming.com/) · [archive](https://web.archive.org/web/20261204062829/https://www.eventstorming.com/)
* **Nick Tune** : strategic architecture, splitting domains and aligning them with teams. *Architecture Modernization*
* **Susanne Kaiser** : links DDD, Wardley Mapping and Team Topologies to align strategy, architecture and organization. *Adaptive Systems with Domain-Driven Design, Wardley Mapping, and Team Topologies*
* **Mathias Verraes** : model design, event modeling and the evolution of complex domains. [https://verraes.net/](https://verraes.net/) · [archive](https://web.archive.org/web/20261114001425/https://verraes.net/)
* **Scott Millett** : a very practical approach to DDD patterns in real systems. *Patterns, Principles, and Practices of Domain-Driven Design*
* **Jimmy Bogard** : creator of MediatR and AutoMapper, advocate of the Vertical Slice Architecture. [https://www.jimmybogard.com/](https://www.jimmybogard.com/) · [archive](https://web.archive.org/web/20261028093317/https://www.jimmybogard.com/)
* **Derek Comartin** : modular monoliths, business boundaries and event-driven architectures, very concretely. [https://codeopinion.com/](https://codeopinion.com/) · [archive](https://web.archive.org/web/20261028054236/https://codeopinion.com/)
* **Scott Wlaschin** : a functional view of business modeling, with types and valid states. [https://fsharpforfunandprofit.com/](https://fsharpforfunandprofit.com/) · [archive](https://web.archive.org/web/20261004224240/https://fsharpforfunandprofit.com/) · *Domain Modeling Made Functional*

## Microservices, distributed systems and data architectures

Beyond the code, to understand how complex systems behave.

* ⭐ **Martin Kleppmann** : distributed systems, transactions, replication, consensus and data architectures; his site gathers articles, papers, university courses and talks. [https://martin.kleppmann.com/](https://martin.kleppmann.com/) · [archive](https://web.archive.org/web/20261208185013/https://martin.kleppmann.com/)
* ⭐ **Sam Newman** : microservices, how to split them and how to migrate from a monolith. [https://samnewman.io/](https://samnewman.io/) · [archive](https://web.archive.org/web/20261106062937/https://samnewman.io/)
* ⭐ **Chris Richardson** : the patterns of microservices: Saga, Transactional Outbox, API Gateway and other recurring problems. [https://microservices.io/](https://microservices.io/) · [archive](https://web.archive.org/web/20261209163325/https://microservices.io/)
* **James Lewis** : co-author with Fowler of the founding article on the characteristics of microservices. [https://martinfowler.com/articles/microservices.html](https://martinfowler.com/articles/microservices.html) · [archive](https://web.archive.org/web/20261208150230/https://martinfowler.com/articles/microservices.html)
* ⭐ **Leslie Lamport** : logical clocks, Paxos, consensus and TLA+. [https://lamport.azurewebsites.net/](https://lamport.azurewebsites.net/) · [archive](https://web.archive.org/web/20261117235316/https://lamport.azurewebsites.net/)
* ⭐ **Pat Helland** : distributed transactions, consistency and immutability of data. *Life Beyond Distributed Transactions* · *Immutability Changes Everything*
* **Eric Brewer** : the CAP conjecture, key to the trade-offs of distributed systems. Papers · talks
* ⭐ **Werner Vogels** : a pragmatic view of very large scale architectures, resilience and eventual consistency. [https://www.allthingsdistributed.com/](https://www.allthingsdistributed.com/) · [archive](https://web.archive.org/web/20261210101821/https://www.allthingsdistributed.com/)
* ⭐ **Jeff Dean** : co-designer of MapReduce and Bigtable, major actor of engineering at Google scale. MapReduce paper : [https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/) · [archive](https://web.archive.org/web/20261212051512/https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/)
* **Sanjay Ghemawat** : co-creator of several foundations of Google's distributed infrastructure. Google papers: GFS, MapReduce, Bigtable
* **Jay Kreps** : co-creator of Apache Kafka, thinker of log-centric architectures and data streams. *The Log* · *I Heart Logs*
* **Kyle Kingsbury (Aphyr)** : creator of Jepsen, which puts the consistency guarantees of distributed databases to the test. [https://jepsen.io/](https://jepsen.io/) · [archive](https://web.archive.org/web/20261210114449/https://jepsen.io/)
* **Marc Brooker** : high quality analyses of concurrency, latency, distributed systems and their trade-offs. [https://brooker.co.za/blog/](https://brooker.co.za/blog/) · [archive](https://web.archive.org/web/20261209064523/https://brooker.co.za/blog/)
* **Tyler Akidau** : major figure of modern stream processing, on event time and late data. *Streaming Systems*
* **Zhamak Dehghani** : creator of the Data Mesh, which gives the responsibility of data to business domains. [https://www.datamesh-architecture.com/](https://www.datamesh-architecture.com/) · [archive](https://web.archive.org/web/20261124173119/https://www.datamesh-architecture.com/)
* **Roberto Vitillo** : a very good teacher of the fundamentals of distributed systems. [https://robertovitillo.com/](https://robertovitillo.com/) · [archive](https://web.archive.org/web/20260821014234/https://robertovitillo.com/) · *Understanding Distributed Systems*
* **Pramod Sadalage** : polyglot persistence, evolution and refactoring of databases. *NoSQL Distilled* · *Refactoring Databases*
* **Michael Stonebraker** : creator of Ingres and Postgres, major contributor to the evolution of database architectures. MIT papers · talks

For this part, I would start with Martin Kleppmann.

## Java, the JVM and its ecosystem

A category of its own: Java is a great field to study language design, backward compatibility and the evolution of a platform over decades.

* ⭐ **James Gosling** : creator of Java, to understand the founding decisions of a language designed for portability. Interviews · talks
* ⭐ **Brian Goetz** : design of the Java language, concurrency, abstractions and the evolution of the type system. [https://inside.java/](https://inside.java/) · [archive](https://web.archive.org/web/20261208110646/https://inside.java/) · *Java Concurrency in Practice*
* ⭐ **Mark Reinhold** : central figure of the evolution of the Java platform, its modules and the JEP process. [https://openjdk.org/](https://openjdk.org/) · [archive](https://web.archive.org/web/20230315035748/https://openjdk.org/) · Inside Java
* ⭐ **Joshua Bloch** : designer of many Java APIs, the reference on the design of robust interfaces and libraries. *Effective Java* · *How to Design a Good API and Why It Matters*
* ⭐ **Doug Lea** : behind most of the modern concurrency abstractions of Java. [https://gee.cs.oswego.edu/dl/](https://gee.cs.oswego.edu/dl/) · [archive](https://web.archive.org/web/20260702190328/https://gee.cs.oswego.edu/dl/)
* **Ron Pressler** : central figure of Project Loom, for structured concurrency and virtual threads. Inside Java
* **John Rose** : pioneer of the evolution of the JVM, `invokedynamic` and Project Valhalla. OpenJDK · JVM talks
* **Rod Johnson** : creator of Spring, whose history explains dependency injection and the simplification of Java EE architectures. *Expert One-on-One J2EE Design and Development*
* **Gavin King** : creator of Hibernate and Ceylon, on persistence and type systems. Talks · Hibernate
* **Emmanuel Bernard** : major contributor to Hibernate and Quarkus, on the design of modern Java frameworks. [https://emmanuelbernard.com/](https://emmanuelbernard.com/) · [archive](https://web.archive.org/web/20260817202931/https://emmanuelbernard.com/)
* **Stéphane Nicoll** : major contributor to Spring, on the design and maintainability of frameworks. Spring blog · talks
* **Juergen Hoeller** : co-creator and long-time architect of the Spring Framework. Spring blog · talks
* **Aleksey Shipilev** : JVM performance, benchmarks, memory and the subtleties of concurrency. [https://shipilev.net/](https://shipilev.net/) · [archive](https://web.archive.org/web/20211212000637/https://shipilev.net/)
* **Cliff Click** : major figure of JIT compilation and concurrent data structures. Papers · JVM talks
* **Rémi Forax** : a French-speaking thinker of Java, the JVM and language design. Devoxx talks · [https://github.com/forax](https://github.com/forax) · [archive](https://web.archive.org/web/20260930192215/https://github.com/forax)
* **Venkat Subramaniam** : a very good teacher of functional programming, code quality and the evolution of Java paradigms. [https://agiledeveloper.com/](https://agiledeveloper.com/) · [archive](https://web.archive.org/web/20261118193709/https://agiledeveloper.com/)

The discussions between Brian Goetz and Mark Reinhold are worth following: they show how a mature platform arbitrates between innovation, language consistency and compatibility.

## Language creators and paradigm thinkers

Worth studying even without using their languages: their thoughts on abstractions, types, concurrency, simplicity and complexity go far beyond their creations.

* ⭐ **Rich Hickey** : creator of Clojure and Datomic, probably one of the most interesting contemporary thinkers on simplicity and immutability. [https://clojure.org/community/resources](https://clojure.org/community/resources) · [archive](https://web.archive.org/web/20261206234128/https://clojure.org/community/resources) · *Simple Made Easy*
* ⭐ **Bjarne Stroustrup** : creator of C++, on efficient abstractions, RAII and zero-overhead language design. [https://www.stroustrup.com/](https://www.stroustrup.com/) · [archive](https://web.archive.org/web/20261210194239/https://www.stroustrup.com/)
* ⭐ **Anders Hejlsberg** : creator of Turbo Pascal, lead designer of Delphi, C# and TypeScript, remarkable for his pragmatic type systems. Interviews · Microsoft talks
* ⭐ **Guido van Rossum** : creator of Python, advocate of readability and pragmatic language design. [https://neopythonic.blogspot.com/](https://neopythonic.blogspot.com/) · [archive](https://web.archive.org/web/20261030195714/https://neopythonic.blogspot.com/)
* ⭐ **Dennis Ritchie** : creator of C and co-creator of Unix. [https://www.bell-labs.com/usr/dmr/www/](https://www.bell-labs.com/usr/dmr/www/) · [archive](https://web.archive.org/web/20250119132659/https://www.bell-labs.com/usr/dmr/www/)
* ⭐ **Ken Thompson** : co-creator of Unix and Go, who builds simple and powerful systems. *Reflections on Trusting Trust*
* ⭐ **Rob Pike** : co-creator of Go, contributor to Plan 9 and UTF-8, advocate of simplicity and composition. [https://commandcenter.blogspot.com/](https://commandcenter.blogspot.com/) · [archive](https://web.archive.org/web/20261118111149/https://commandcenter.blogspot.com/)
* **Brian Kernighan** : historical figure of Unix, co-author of essential books on C, Go and the philosophy of programming. [https://www.cs.princeton.edu/~bwk/](https://www.cs.princeton.edu/~bwk/) · [archive](https://web.archive.org/web/20261024095315/https://www.cs.princeton.edu/~bwk/)
* ⭐ **Joe Armstrong** : co-creator of Erlang, pioneer of concurrent, distributed and fault-tolerant architectures. [https://joearms.github.io/](https://joearms.github.io/) · [archive](https://web.archive.org/web/20261115101006/https://joearms.github.io/)
* **Robert Virding** : co-creator of Erlang, on concurrency models and robust systems. BEAM talks
* ⭐ **Martin Odersky** : creator of Scala, on the convergence of object-oriented and functional programming and type systems. [https://www.scala-lang.org/](https://www.scala-lang.org/) · [archive](https://web.archive.org/web/20261211212507/https://www.scala-lang.org/)
* ⭐ **Simon Peyton Jones** : co-designer of Haskell, key figure of functional programming and compilers. [https://simon.peytonjones.org/](https://simon.peytonjones.org/) · [archive](https://web.archive.org/web/20261202174531/https://simon.peytonjones.org/)
* **Philip Wadler** : monads, type systems and the theory of functional programming. [https://homepages.inf.ed.ac.uk/wadler/](https://homepages.inf.ed.ac.uk/wadler/) · [archive](https://web.archive.org/web/20261202192159/https://homepages.inf.ed.ac.uk/wadler/)
* **John Hughes** : co-designer of Haskell and co-creator of QuickCheck, pioneer of property-based testing. *Why Functional Programming Matters*
* **Don Syme** : creator of F#, a pragmatic application of functional programming. [https://dsyme.net/](https://dsyme.net/) · [archive](https://web.archive.org/web/20260917222147/https://dsyme.net/)
* **Graydon Hoare** : original creator of Rust, on memory safety and design trade-offs. [https://graydon2.dreamwidth.org/](https://graydon2.dreamwidth.org/) · [archive](https://web.archive.org/web/20260924120852/https://graydon2.dreamwidth.org/)
* **Chris Lattner** : original creator of LLVM and Swift, co-creator of MLIR, central figure of modern compiler infrastructures. [https://nondot.org/sabre/](https://nondot.org/sabre/) · [archive](https://web.archive.org/web/20261129144407/https://nondot.org/sabre/)
* **Brendan Eich** : creator of JavaScript, the evolution of a language under exceptional compatibility constraints. [https://brendaneich.com/](https://brendaneich.com/) · [archive](https://web.archive.org/web/20261208150910/https://brendaneich.com/)
* **Yukihiro Matsumoto (Matz)** : creator of Ruby, a language design centered on the developer as a human. Interviews · talks
* **Larry Wall** : creator of Perl, an expressive and non-dogmatic view of programming. *Programming Perl*
* **Andrew Kelley** : creator of Zig, on simple languages and control of execution costs. [https://andrewkelley.me/](https://andrewkelley.me/) · [archive](https://web.archive.org/web/20261203231027/https://andrewkelley.me/)
* **Evan Czaplicki** : creator of Elm and The Elm Architecture, on application state and reliable frontends. [https://elm-lang.org/](https://elm-lang.org/) · [archive](https://web.archive.org/web/20261209182440/https://elm-lang.org/)
* **José Valim** : creator of Elixir, who makes the concurrency and resilience of the BEAM accessible. [https://elixir-lang.org/](https://elixir-lang.org/) · [archive](https://web.archive.org/web/20190422222127/https://elixir-lang.org/) · talks
* **Walter Bright** : creator of the D language, on performance and compiler design. [https://www.walterbright.com/](https://www.walterbright.com/) · [archive](https://web.archive.org/web/20261206090653/https://www.walterbright.com/)
* ⭐ **Alan Kay** : pioneer of Smalltalk and of the original object-oriented thinking, based on messages and encapsulation. *The Early History of Smalltalk* · talks

To discover the motivations of language creators: the book *Masterminds of Programming*, interviews with many historical language designers.

### Three talks to watch, whatever your language

* **Rich Hickey : Simple Made Easy**, the fundamental difference between simple and easy. [https://www.youtube.com/watch?v=SxdOUGdseq4](https://www.youtube.com/watch?v=SxdOUGdseq4) · [archive](https://web.archive.org/web/20261206202039/https://www.youtube.com/watch?v=SxdOUGdseq4)
* **Joe Armstrong : The Mess We're In**, questioning the complexity piled up in our systems. [https://www.youtube.com/watch?v=lKXe3HUG2l4](https://www.youtube.com/watch?v=lKXe3HUG2l4) · [archive](https://web.archive.org/web/20261122145245/https://www.youtube.com/watch?v=lKXe3HUG2l4)
* **Joshua Bloch : How to Design a Good API and Why It Matters**, design principles for interfaces that stand the test of time. [https://www.youtube.com/watch?v=aAb7hSCtvGw](https://www.youtube.com/watch?v=aAb7hSCtvGw) · [archive](https://web.archive.org/web/20261122063822/https://www.youtube.com/watch?v=aAb7hSCtvGw)

## Creators of remarkable technologies and products

Not just entrepreneurs: engineers who made a decisive technical contribution to products, tools or infrastructures.

* ⭐ **Linus Torvalds** (Linux, Git) : a pragmatic view of engineering, performance and the maintenance of huge projects. [https://github.com/torvalds](https://github.com/torvalds) · [archive](https://web.archive.org/web/20261211003222/https://github.com/torvalds) · interviews
* ⭐ **Tim Berners-Lee** (World Wide Web) : how open standards and decentralized architectures build universal ecosystems. [https://www.w3.org/People/Berners-Lee/](https://www.w3.org/People/Berners-Lee/) · [archive](https://web.archive.org/web/20261208153554/https://www.w3.org/People/Berners-Lee/)
* ⭐ **Roy Fielding** (REST, Apache HTTP Server) : read his thesis to understand REST as an architectural style rather than JSON over HTTP. [https://ics.uci.edu/~fielding/pubs/dissertation/top.htm](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm) · [archive](https://web.archive.org/web/20261210115145/https://ics.uci.edu/~fielding/pubs/dissertation/top.htm)
* ⭐ **Richard Hipp** (SQLite) : an exceptional example of simplicity, rigor, testing strategy and long-term stability. [https://sqlite.org/](https://sqlite.org/) · [archive](https://web.archive.org/web/20261211150320/https://sqlite.org/)
* ⭐ **Salvatore Sanfilippo, antirez** (Redis) : a pragmatic design philosophy, a search for simplicity and a deep understanding of performance. [https://antirez.com/](https://antirez.com/) · [archive](https://web.archive.org/web/20121002212525/https://antirez.com/)
* ⭐ **Fabrice Bellard** (QEMU, FFmpeg, QuickJS) : an exceptional French engineer, who builds complex systems with a deep mastery of the fundamentals. [https://bellard.org/](https://bellard.org/) · [archive](https://web.archive.org/web/20261115144337/https://bellard.org/)
* **Solomon Hykes** (Docker) : how a good abstraction can democratize a complex infrastructure technology. Interviews · talks
* **Joe Beda** (Kubernetes, co-creator) : declarative systems and orchestration abstractions. Talks
* **Brendan Burns** (Kubernetes, co-creator) : patterns of distributed systems and cloud-native architectures. *Designing Distributed Systems*
* **Craig McLuckie** (Kubernetes, co-creator) : the birth of cloud-native platforms and their extensibility model. Talks
* **Mitchell Hashimoto** (Vagrant, Terraform, Ghostty) : infrastructure tools built from pragmatic abstractions. [https://mitchellh.com/](https://mitchellh.com/) · [archive](https://web.archive.org/web/20261212194122/https://mitchellh.com/)
* **Armon Dadgar** (Consul, Vault, co-founder of HashiCorp) : distributed infrastructures, security and secret management. Talks
* **Shay Banon** (Elasticsearch) : how a search engine became a distributed platform. Interviews · talks
* **David Heinemeier Hansson, DHH** (Ruby on Rails) : an assumed view of application simplicity, monoliths and the productivity of small teams. [https://world.hey.com/dhh](https://world.hey.com/dhh) · [archive](https://web.archive.org/web/20261207173202/https://world.hey.com/dhh)
* **Evan You** (Vue.js, Vite) : progressive developer tools and control of frontend complexity. Talks · GitHub
* **Jordan Walke** (React) : the shift to declarative user interfaces. Talks
* **Dan Abramov** (Redux, co-creator) : a great explainer of the mental models of React, state management and composition. [https://overreacted.io/](https://overreacted.io/) · [archive](https://web.archive.org/web/20261211221142/https://overreacted.io/)
* **Ryan Dahl** (Node.js, Deno) : he analyzes the mistakes of his own creation to design a new generation of runtime. Talks · *10 Things I Regret About Node.js*
* **John Carmack** (Doom, Quake, id Tech engines) : optimization, performance, technical discipline and solving hard problems. Talks · interviews
* **Jonathan Blow** (Braid, The Witness, the Jai language) : a radical critique of software complexity, excessive abstractions and lost performance. Talks
* **Casey Muratori** (Handmade Hero) : a deep understanding of the machine, data-oriented programming and a critique of costly abstractions. [https://mollyrocket.com/#handmade](https://mollyrocket.com/#handmade) · [archive](https://web.archive.org/web/20261210073955/https://mollyrocket.com/#handmade)
* **David Beazley** (SWIG, PLY, Python tools) : explains the deep mechanisms of programming by rebuilding the abstractions. [https://www.dabeaz.com/](https://www.dabeaz.com/) · [archive](https://web.archive.org/web/20261203034324/https://www.dabeaz.com/)

## Software engineering, DevOps and operational excellence

A good architecture cannot be separated from the way software is built, deployed, observed and maintained.

* ⭐ **Dave Farley** : software engineering as an experimental discipline built on feedback, quality and control of complexity; a good complement to Fowler and Uncle Bob, from end to end and not only code quality. [https://www.youtube.com/c/ContinuousDelivery](https://www.youtube.com/c/ContinuousDelivery) · [archive](https://web.archive.org/web/20261203203134/https://www.youtube.com/c/ContinuousDelivery)
* ⭐ **Jez Humble** : pioneer of Continuous Delivery, release automation and team performance. [https://continuousdelivery.com/](https://continuousdelivery.com/) · [archive](https://web.archive.org/web/20261207041110/https://continuousdelivery.com/)
* ⭐ **Nicole Forsgren** : a scientific and empirical approach to the performance of technical organizations, with DORA. *Accelerate*
* **Gene Kim** : links DevOps, value streams, work organization and the performance of tech companies. *The Phoenix Project* · *The Unicorn Project*
* ⭐ **Charity Majors** : observability, debugging in production and developers owning their code. [https://charity.wtf/](https://charity.wtf/) · [archive](https://web.archive.org/web/20261124040748/https://charity.wtf/)
* ⭐ **Brendan Gregg** : the world reference of performance engineering, creator of flame graphs. [https://www.brendangregg.com/](https://www.brendangregg.com/) · [archive](https://web.archive.org/web/20261210150035/https://www.brendangregg.com/)
* **John Allspaw** : organizational resilience and incident analysis without looking for a culprit. Papers · talks
* **Cindy Sridharan** : observability, testing in production and the reality of distributed systems. *Distributed Systems Observability*
* **Dan Luu** : takes apart common beliefs of software engineering with measures, experiments and data. [https://danluu.com/](https://danluu.com/)
* **Julia Evans** : makes the deep mechanisms of Linux, networks, Git and system tools accessible. [https://jvns.ca/](https://jvns.ca/) · [archive](https://web.archive.org/web/20261210114922/https://jvns.ca/)
* **Hillel Wayne** : makes formal methods and software verification accessible. [https://www.hillelwayne.com/](https://www.hillelwayne.com/) · [archive](https://web.archive.org/web/20261210054904/https://www.hillelwayne.com/)
* **Mary Poppendieck** : central figure of Lean Software Development, who brought Lean thinking to software engineering. *Lean Software Development*
* **Tom Poppendieck** : co-author of the principles of Lean Software Development, on flow and feedback loops. *Implementing Lean Software Development*

## Architecture, organization and technical leadership

The thinkers of the relation between the architecture of systems, the architecture of teams and business strategy.

* ⭐ **Melvin Conway** : Conway's law, why the human organization shows in the software architecture. [https://www.melconway.com/Home/Committees_Paper.html](https://www.melconway.com/Home/Committees_Paper.html) · [archive](https://web.archive.org/web/20261204041242/https://www.melconway.com/Home/Committees_Paper.html)
* ⭐ **Simon Wardley** : creator of Wardley Mapping, which links technology decisions to strategy and to the maturity of components. [https://learnwardleymapping.com/](https://learnwardleymapping.com/) · [archive](https://web.archive.org/web/20261204140602/https://learnwardleymapping.com/)
* ⭐ **Matthew Skelton** : co-creator of Team Topologies, the design of teams for a fast flow of delivery. [https://teamtopologies.com/](https://teamtopologies.com/) · [archive](https://web.archive.org/web/20261205220955/https://teamtopologies.com/)
* **Manuel Pais** : co-creator of Team Topologies, on interaction modes and dependencies between teams. *Team Topologies*
* ⭐ **Will Larson** : the current reference on the Staff Engineer role, technical strategy and engineering organizations. [https://lethain.com/](https://lethain.com/) · [archive](https://web.archive.org/web/20261129204103/https://lethain.com/)
* **Camille Fournier** : technical management, leadership and the growth of engineers. *The Manager's Path*
* **Tanya Reilly** : the Staff Engineer role, invisible technical work and influence without authority. [https://www.noidea.dog/](https://www.noidea.dog/) · [archive](https://web.archive.org/web/20261111142039/https://www.noidea.dog/)
* **Patrick Kua** : links technical leadership, evolutionary architecture and team development. [https://www.patkua.com/](https://www.patkua.com/) · [archive](https://web.archive.org/web/20261008041740/https://www.patkua.com/)
* **Randy Shoup** : concrete experience reports on evolving architectures and high-performing engineering organizations. QCon and GOTO talks
* **Gregor Hohpe**, already met above, belongs here too: the architect who links technical decisions to the stakes of management.

## Founding fathers and historical figures

Their texts bring back the origins of concepts that are today sometimes distorted, reinvented or renamed.

* ⭐ **Edsger W. Dijkstra** : one of the greatest thinkers of programming, program correctness and the intellectual control of complexity. [https://www.cs.utexas.edu/~EWD/](https://www.cs.utexas.edu/~EWD/) · [archive](https://web.archive.org/web/20261208101537/https://www.cs.utexas.edu/~EWD/)
* ⭐ **Fred Brooks** : essential and accidental complexity, and the limits of how software projects are organized. *The Mythical Man-Month* · *No Silver Bullet*
* ⭐ **Donald Knuth** : algorithms, intellectual rigor and literate programming; creator of TeX. [https://www-cs-faculty.stanford.edu/~knuth/](https://www-cs-faculty.stanford.edu/~knuth/) · [archive](https://web.archive.org/web/20261209005653/https://www-cs-faculty.stanford.edu/~knuth/)
* ⭐ **Christopher Alexander** : an architect of buildings, whose pattern languages directly inspired software design patterns. *A Pattern Language* · *The Timeless Way of Building*
* ⭐ **Tony Hoare** : creator of Quicksort and CSP, a fundamental reference on concurrency and program correctness. *Communicating Sequential Processes*
* **Barbara Liskov** : the Liskov substitution principle and fundamental work on data abstraction. MIT papers · talks
* **Niklaus Wirth** : creator of Pascal, Modula-2 and Oberon, advocate of simple, structured and lean software. *Algorithms + Data Structures = Programs*
* **Ole-Johan Dahl** : co-creator of Simula, pioneer of classes, objects and object-oriented abstractions. *Structured Programming*
* **Kristen Nygaard** : co-creator of Simula, who brought structuring concepts of object-oriented modeling. Historical papers
* **Grace Hopper** : pioneer of compilers and high-level languages. Archives · historical talks
* **Margaret Hamilton** : pioneer of software engineering for critical systems, for the Apollo program. NASA archives · interviews
* **Edgar F. Codd** : creator of the relational model, one of the most lasting abstractions in computing. *A Relational Model of Data for Large Shared Data Banks*
* **Jim Gray** : pioneer of transactions, reliability and database system design. *Transaction Processing: Concepts and Techniques*
* **Peter Naur** : programming is first building an understanding of the system, not only producing code. *Programming as Theory Building*
* **Douglas Engelbart** : visionary of interactive computing and of augmenting human intellect. *The Mother of All Demos*
* **John McCarthy** : creator of Lisp and pioneer of artificial intelligence, with a huge influence on functional programming. Stanford papers
* **Robin Milner** : creator of ML, fundamental contributor to type systems and concurrency models. Academic papers
* **Ivar Jacobson** : creator of use cases and co-creator of UML, major figure of software modeling. *Object-Oriented Software Engineering*

Reading them shows that many current debates on modularity, complexity, abstractions and reliability already existed decades ago.

## A selection of 25 to know first

To build a real architect culture, beyond the mastery of frameworks, here is the core I would keep.

* Application architecture : Martin Fowler, Neal Ford, Mark Richards, Robert C. Martin, Gregor Hohpe, Alistair Cockburn
* Complexity and design : John Ousterhout, Rich Hickey, David Parnas, Kent Beck, Erich Gamma, Fred Brooks
* Business modeling : Eric Evans, Vlad Khononov, Greg Young
* Distributed systems : Martin Kleppmann, Pat Helland, Leslie Lamport, Sam Newman, Michael Nygard
* Languages and platforms : Brian Goetz, Joshua Bloch, Alan Kay
* Engineering and strategy : Dave Farley, Simon Wardley

## 15 blogs for a feed reader

For a deep technical watch, rather than following the daily trends of LinkedIn.

* Martin Fowler, architecture and design : [https://martinfowler.com/](https://martinfowler.com/) · [archive](https://web.archive.org/web/20261211111320/https://martinfowler.com/)
* Neal Ford, evolutionary architecture : [https://nealford.com/](https://nealford.com/) · [archive](https://web.archive.org/web/20261211102002/https://nealford.com/)
* Mark Richards, architecture : [https://www.developertoarchitect.com/](https://www.developertoarchitect.com/) · [archive](https://web.archive.org/web/20261102232954/https://www.developertoarchitect.com/)
* Gregor Hohpe, architecture and strategy : [https://architectelevator.com/](https://architectelevator.com/) · [archive](https://web.archive.org/web/20261129133301/https://architectelevator.com/)
* Vlad Khononov, DDD and coupling : [https://vladikk.com/](https://vladikk.com/) · [archive](https://web.archive.org/web/20260612210116/https://vladikk.com/)
* Martin Kleppmann, distributed systems : [https://martin.kleppmann.com/](https://martin.kleppmann.com/) · [archive](https://web.archive.org/web/20261208185013/https://martin.kleppmann.com/)
* Uncle Bob, software design : [https://blog.cleancoder.com/](https://blog.cleancoder.com/) · [archive](https://web.archive.org/web/20261101170930/https://blog.cleancoder.com/)
* Brian Goetz, Mark Reinhold and others, Java and the JVM : [https://inside.java/](https://inside.java/) · [archive](https://web.archive.org/web/20261208110646/https://inside.java/)
* Marc Brooker, distributed systems : [https://brooker.co.za/blog/](https://brooker.co.za/blog/) · [archive](https://web.archive.org/web/20261209064523/https://brooker.co.za/blog/)
* Werner Vogels, large scale architecture : [https://www.allthingsdistributed.com/](https://www.allthingsdistributed.com/) · [archive](https://web.archive.org/web/20261210101821/https://www.allthingsdistributed.com/)
* Dan Luu, engineering and empirical analyses : [https://danluu.com/](https://danluu.com/)
* Charity Majors, observability : [https://charity.wtf/](https://charity.wtf/) · [archive](https://web.archive.org/web/20261124040748/https://charity.wtf/)
* Salvatore Sanfilippo, design and performance : [https://antirez.com/](https://antirez.com/) · [archive](https://web.archive.org/web/20121002212525/https://antirez.com/)
* Will Larson, strategy and leadership : [https://lethain.com/](https://lethain.com/) · [archive](https://web.archive.org/web/20261129204103/https://lethain.com/)
* Hillel Wayne, formal methods : [https://www.hillelwayne.com/](https://www.hillelwayne.com/) · [archive](https://web.archive.org/web/20261210054904/https://www.hillelwayne.com/)

## 15 books for an architect's library

1. *A Philosophy of Software Design*, John Ousterhout : complexity, abstractions, modularity and interface design.
2. *Fundamentals of Software Architecture*, Mark Richards and Neal Ford : a structured and cross-cutting view of the architect's job.
3. *Software Architecture: The Hard Parts*, Neal Ford et al. : architectural trade-offs in distributed systems.
4. *Domain-Driven Design*, Eric Evans : modeling business complexity.
5. *Designing Data-Intensive Applications*, Martin Kleppmann : the foundations of distributed systems and data management.
6. *Patterns of Enterprise Application Architecture*, Martin Fowler : the basic vocabulary of application architecture.
7. *Clean Architecture*, Robert C. Martin : boundaries, dependencies and independence of the business.
8. *Balancing Coupling in Software Design*, Vlad Khononov : a deep and nuanced understanding of coupling.
9. *Release It!*, Michael Nygard : designing systems that survive production.
10. *The Software Architect Elevator*, Gregor Hohpe : the architect as the link between strategy and technology.
11. *Modern Software Engineering*, Dave Farley : software development as an experimental discipline.
12. *Effective Java*, Joshua Bloch : API design principles that go far beyond Java.
13. *Building Evolutionary Architectures*, Neal Ford et al. : architectures that keep adapting.
14. *The Mythical Man-Month*, Fred Brooks : the intrinsic limits of software projects.
15. *Team Topologies*, Matthew Skelton and Manuel Pais : designing human and technical architectures together.

## Conferences and sources to follow

To discover new thinkers of software engineering.

* GOTO Conferences, architecture, languages, design, distributed systems : [https://www.youtube.com/@GOTO-](https://www.youtube.com/@GOTO-) · [archive](https://web.archive.org/web/20261209123929/https://www.youtube.com/@GOTO-)
* Strange Loop, paradigms, research, new ideas : [https://www.youtube.com/@StrangeLoopConf](https://www.youtube.com/@StrangeLoopConf) · [archive](https://web.archive.org/web/20261118183344/https://www.youtube.com/@StrangeLoopConf)
* QCon / InfoQ, architecture and experience reports at scale : [https://www.infoq.com/](https://www.infoq.com/) · [archive](https://web.archive.org/web/20261211152926/https://www.infoq.com/)
* Devoxx, Java, architecture and engineering : [https://www.youtube.com/@DevoxxForever](https://www.youtube.com/@DevoxxForever) · [archive](https://web.archive.org/web/20261202181911/https://www.youtube.com/@DevoxxForever)
* NDC Conferences, design, architecture and good practices : [https://www.youtube.com/@NDC](https://www.youtube.com/@NDC) · [archive](https://web.archive.org/web/20261124132434/https://www.youtube.com/@NDC)
* DDD Europe, DDD, modeling and strategic architecture : [https://dddeurope.com/](https://dddeurope.com/) · [archive](https://web.archive.org/web/20261203222020/https://dddeurope.com/)
* ACM Queue, in-depth technical articles : [https://queue.acm.org/](https://queue.acm.org/) · [archive](https://web.archive.org/web/20261015172841/https://queue.acm.org/)
* USENIX, research, systems, security and infrastructures : [https://www.usenix.org/](https://www.usenix.org/) · [archive](https://web.archive.org/web/20261207055853/https://www.usenix.org/)
* Papers We Love, fundamental scientific papers : [https://paperswelove.org/](https://paperswelove.org/) · [archive](https://web.archive.org/web/20261205142557/https://paperswelove.org/)
* Computer History Museum, history of technologies and interviews with their creators : [https://computerhistory.org/](https://computerhistory.org/) · [archive](https://web.archive.org/web/20261209190126/https://computerhistory.org/)

## Thinkers to confront on purpose

Probably the most rewarding exercise to build your own architectural thinking: not to turn these authors into gurus, but to confront their mental models.

* Robert C. Martin / John Ousterhout : small functions against deep modules and simple interfaces.
* Alan Kay / Rich Hickey : encapsulation, messages, identity, state and immutability.
* Sam Newman / DHH : microservices against a well-structured monolith.
* Martin Fowler / Casey Muratori : business abstractions against control of the real costs of the machine.
* Kent Beck / Leslie Lamport : incremental design, empirical feedback and formal specification.
* Greg Young / Martin Kleppmann : business events, persistence, time and consistency.
* Neal Ford / Fred Brooks : architectural evolution and the intrinsic complexity of software.
* Linus Torvalds / Robert C. Martin : system pragmatism and code design principles.
* Eric Evans / Rich Hickey : domain modeling, objects, data and identity.
* Simon Wardley / Gregor Hohpe : technology strategy and architectural decisions.

These pairs are reading axes I suggest, not necessarily public disagreements between the authors. The selection is deliberately not exhaustive, with a bias towards application architecture, the backend and the Java ecosystem.

To begin : Fowler, Ousterhout, Hickey, Evans, Kleppmann, Hohpe and Farley. Together, these seven cover the structure of software, complexity, abstractions, the business, distributed systems, strategy and engineering discipline: a good base to build your own philosophy of software engineering, independently of technology trends.
