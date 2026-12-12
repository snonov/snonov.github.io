---
layout: post
title: "Walk on the web flow 20230418"
date: 2023-04-18 
tags : Diagram Sequence Devoxx Rex Keyboard Typing Web Fingerprint Miller File Wrangle Java17 Performance Git Springboot Joshlong Jmm Memory Java Micrometer Observability Developper Oracle Licenses Yaml Docker Distroless Kubernetes Migration Database Flyway Liquibase Loom Virtualthread Cloud Localstack Aws Distributedsystem Monorepo Bazel Google Buck Meta Ratelimiter Enum Twitter Opensource Recommandation Postgresql Test Fakes Mocks Spies Stubs Lamportclock Gof Designpattern Dp Webflowwalk
---

## Architecture  

Explaining Distributed Systems Like I'm 5    
* [https://www.youtube.com/watch?v=CESKgdNiKJw](https://www.youtube.com/watch?v=CESKgdNiKJw) · [archive](https://web.archive.org/web/20230326103115/https://www.youtube.com/watch?v=CESKgdNiKJw)    

Design a rate limiter    
* [https://medium.com/@meenak1996/system-design-of-rate-limiter-from-basic-to-distributed-environment-44e05a42d2dc](https://medium.com/@meenak1996/system-design-of-rate-limiter-from-basic-to-distributed-environment-44e05a42d2dc) · [archive](https://web.archive.org/web/20261209215830/https://medium.com/@meenak1996/system-design-of-rate-limiter-from-basic-to-distributed-environment-44e05a42d2dc)    

Lamport clock : Use logical timestamps as a version for a value to allow ordering of values across servers    
* [https://en.wikipedia.org/wiki/Lamport_timestamp](https://en.wikipedia.org/wiki/Lamport_timestamp) · [archive](https://web.archive.org/web/20230417010931/https://en.wikipedia.org/wiki/Lamport_timestamp)    
* [https://martinfowler.com/articles/patterns-of-distributed-systems/lamport-clock.html](https://martinfowler.com/articles/patterns-of-distributed-systems/lamport-clock.html) · [archive](https://web.archive.org/web/20230320190226/https://martinfowler.com/articles/patterns-of-distributed-systems/lamport-clock.html)    
* [https://medium.com/@girinath2452001/the-importance-of-lamport-clocks-in-distributed-systems-374019ac4081](https://medium.com/@girinath2452001/the-importance-of-lamport-clocks-in-distributed-systems-374019ac4081)     

Review security aspect     
* [https://blog.bytebytego.com/p/password-session-cookie-token-jwt](https://blog.bytebytego.com/p/password-session-cookie-token-jwt) · [archive](https://web.archive.org/web/20230412205503/https://blog.bytebytego.com/p/password-session-cookie-token-jwt)    
* [https://blog.bytebytego.com/p/password-session-cookie-token-jwt-ec1](https://blog.bytebytego.com/p/password-session-cookie-token-jwt-ec1) · [archive](https://web.archive.org/web/20230414002548/https://blog.bytebytego.com/p/password-session-cookie-token-jwt-ec1)   

## Dev   

Java 17 perfomance    
* [https://ionutbalosin.com/2023/03/jvm-performance-comparison-for-jdk-17/](https://ionutbalosin.com/2023/03/jvm-performance-comparison-for-jdk-17/) · [archive](https://web.archive.org/web/20230415110147/https://ionutbalosin.com/2023/03/jvm-performance-comparison-for-jdk-17/)     

JMM java memory model resources page    
* [http://www.cs.umd.edu/](http://www.cs.umd.edu/) · [archive](https://web.archive.org/web/20230414021340/http://www.cs.umd.edu/)~pugh/java/memoryModel/    

Be awre of Yaml trap     
* [https://ruudvanasseldonk.com/2023/01/11/the-yaml-document-from-hell](https://ruudvanasseldonk.com/2023/01/11/the-yaml-document-from-hell) *(moved)* · [archive](https://web.archive.org/web/20230412233834/https://ruudvanasseldonk.com/2023/01/11/the-yaml-document-from-hell)    

Docker and distroless. No package manager, no shell, more secure but how to debug ?    
* [https://blog.frankel.ch/fearless-distroless/](https://blog.frankel.ch/fearless-distroless/) · [archive](https://web.archive.org/web/20230417020051/https://blog.frankel.ch/fearless-distroless/)      
* [https://github.com/GoogleContainerTools/distroless](https://github.com/GoogleContainerTools/distroless) · [archive](https://web.archive.org/web/20230406065843/https://github.com/GoogleContainerTools/distroless)     

Loom is coming, go to virtual thread, migration tips    
* [https://devblogs.microsoft.com/java/embracing-virtual-threads-migration-tips-for-java-developers/](https://devblogs.microsoft.com/java/embracing-virtual-threads-migration-tips-for-java-developers/) · [archive](https://web.archive.org/web/20230414211558/https://devblogs.microsoft.com/java/embracing-virtual-threads-migration-tips-for-java-developers/)   

Zoom on Java Enum     
* [https://foojay.io/today/hidden-beauties-of-java-enums/](https://foojay.io/today/hidden-beauties-of-java-enums/) · [archive](https://web.archive.org/web/20230411072214/https://foojay.io/today/hidden-beauties-of-java-enums/)   

Test with fakes, mocks, Spies and stubs    
* [https://github.com/pkainulainen/introduction-to-test-doubles](https://github.com/pkainulainen/introduction-to-test-doubles) · [archive](https://web.archive.org/web/20261209220028/https://github.com/pkainulainen/introduction-to-test-doubles)    
* [https://www.petrikainulainen.net/blog/](https://www.petrikainulainen.net/blog/) · [archive](https://web.archive.org/web/20230328221443/https://www.petrikainulainen.net/blog/)    

Revisiting Gang of four aka GoF Design pattern with modern Java     
* Mario Fusco [https://github.com/mariofusco/from-gof-to-lambda](https://github.com/mariofusco/from-gof-to-lambda) · [archive](https://web.archive.org/web/20230409194022/https://github.com/mariofusco/from-gof-to-lambda)
* Rémi Forax [https://github.com/forax/design-pattern-reloaded](https://github.com/forax/design-pattern-reloaded) · [archive](https://web.archive.org/web/20201126101827/https://github.com/forax/design-pattern-reloaded)
* Edson Yanaga [https://github.com/yanaga/revisiting-design-patterns](https://github.com/yanaga/revisiting-design-patterns) · [archive](https://web.archive.org/web/20230324123339/https://github.com/yanaga/revisiting-design-patterns)

## Tool   

Automatically generate interactive sequence diagrams of your Java code's runtime behavior : Appmap    
* [https://dev.to/appmap/automatically-generate-interactive-sequence-diagrams-of-your-java-codes-runtime-behavior-2jg0](https://dev.to/appmap/automatically-generate-interactive-sequence-diagrams-of-your-java-codes-runtime-behavior-2jg0) · [archive](https://web.archive.org/web/20230411200521/https://dev.to/appmap/automatically-generate-interactive-sequence-diagrams-of-your-java-codes-runtime-behavior-2jg0)    
* [https://plugins.jetbrains.com/plugin/16701-appmap](https://plugins.jetbrains.com/plugin/16701-appmap) *(moved)* · [archive](https://web.archive.org/web/20230304212816/https://plugins.jetbrains.com/plugin/16701-appmap)    

Miller, tool to wrangle CSV, TSV, JSON files    
* [https://github.com/johnkerl/miller](https://github.com/johnkerl/miller) · [archive](https://web.archive.org/web/20230417101639/https://github.com/johnkerl/miller)    

Josh Long Git springboot tool    
* [https://github.com/joshlong/git-spring-boot-starter](https://github.com/joshlong/git-spring-boot-starter) · [archive](https://web.archive.org/web/20200919013518/https://github.com/joshlong/git-spring-boot-starter)    

Micrometer, application observability    
* [https://github.com/micrometer-metrics/micrometer](https://github.com/micrometer-metrics/micrometer) · [archive](https://web.archive.org/web/20230324184247/https://github.com/micrometer-metrics/micrometer)    
* [https://foojay.io/today/not-your-grandfathers-logs-a-java-librarys-new-approach-to-observability/](https://foojay.io/today/not-your-grandfathers-logs-a-java-librarys-new-approach-to-observability/) · [archive](https://web.archive.org/web/20230418101122/https://foojay.io/today/not-your-grandfathers-logs-a-java-librarys-new-approach-to-observability/)    

Collection of developper tools     
* [https://digma.ai/blog/the-modern-developer-stack-2022-edition/](https://digma.ai/blog/the-modern-developer-stack-2022-edition/) *(offline)* · [archive](https://web.archive.org/web/20230128034601/https://digma.ai/blog/the-modern-developer-stack-2022-edition/)   

Databases migration tools    
* [https://www.baeldung.com/liquibase-vs-flyway](https://www.baeldung.com/liquibase-vs-flyway) · [archive](https://web.archive.org/web/20230205195559/https://www.baeldung.com/liquibase-vs-flyway)    
* [https://www.liquibase.org/](https://www.liquibase.org/) *(moved)* · [archive](https://web.archive.org/web/20230410175245/https://www.liquibase.org/)    
* [https://flywaydb.org/](https://flywaydb.org/) *(moved)* · [archive](https://web.archive.org/web/20230410180050/https://flywaydb.org/)    

Tool LocalStack : A fully functional local cloud stack Develop and test your cloud and serverless apps offline    
* [https://localstack.cloud/](https://localstack.cloud/) · [archive](https://web.archive.org/web/20230408052235/https://localstack.cloud/)    
* [https://www.infoq.com/news/2023/04/localstack-aws-version-two-ga](https://www.infoq.com/news/2023/04/localstack-aws-version-two-ga) · [archive](https://web.archive.org/web/20230418072956/https://www.infoq.com/news/2023/04/localstack-aws-version-two-ga)     
* ok but if i'm using Azure and not AWS ... [https://stackoverflow.com/questions/53888830/local-cloud-stack-for-azure-similar-to-localstack-for-aws](https://stackoverflow.com/questions/53888830/local-cloud-stack-for-azure-similar-to-localstack-for-aws) · [archive](https://web.archive.org/web/20230415031613/https://stackoverflow.com/questions/53888830/local-cloud-stack-for-azure-similar-to-localstack-for-aws)    

Monorepo tools to help    
* what is a monorepo [https://medium.com/@deshpande.sakalya/what-is-a-monorepo-db434da94e5d](https://medium.com/@deshpande.sakalya/what-is-a-monorepo-db434da94e5d)     
* Bazel (Goole) : [https://bazel.build/](https://bazel.build/) · [archive](https://web.archive.org/web/20230415113703/https://bazel.build/)   
* Buck (Meta) : [https://buck.build/](https://buck.build/) · [archive](https://web.archive.org/web/20230412155056/https://buck.build/)   

PostgreSQL super power   
* [https://event-driven.io/en/postgres_superpowers/](https://event-driven.io/en/postgres_superpowers/) · [archive](https://web.archive.org/web/20230417091905/https://event-driven.io/en/postgres_superpowers/)    

## Various

Devoxx Paris 2023 was last week, some REX    
* [https://github.com/Ardemius/meetups-talks-conferences-notes/tree/master/202304-devoxx-france](https://github.com/Ardemius/meetups-talks-conferences-notes/tree/master/202304-devoxx-france) · [archive](https://web.archive.org/web/20230421003348/https://github.com/Ardemius/meetups-talks-conferences-notes/tree/master/202304-devoxx-france)    
* [https://philippart-s.github.io/blog/articles/conf%C3%A9rences/devoxx-2023/](https://philippart-s.github.io/blog/articles/conf%C3%A9rences/devoxx-2023/) *(offline)* · [archive](https://web.archive.org/web/20230416143803/https://philippart-s.github.io/blog/articles/conf%C3%A9rences/devoxx-2023/)     
 
Learn, score and statistics keyboard typing test    
* [https://www.keybr.com/](https://www.keybr.com/) · [archive](https://web.archive.org/web/20230418120613/https://www.keybr.com/)   

Web fingerprinting     
* [https://www.bitestring.com/posts/2023-03-19-web-fingerprinting-is-worse-than-I-thought.html](https://www.bitestring.com/posts/2023-03-19-web-fingerprinting-is-worse-than-I-thought.html) · [archive](https://web.archive.org/web/20230415111406/https://www.bitestring.com/posts/2023-03-19-web-fingerprinting-is-worse-than-I-thought.html)    

Learn git with gaming    
* [https://ohmygit.org/](https://ohmygit.org/) · [archive](https://web.archive.org/web/20230414191837/https://ohmygit.org/)    

Various Java Oracle Licenses, to find your path    
* [https://redresscompliance.com/oracle-java-licensing-changes-explaned-free/](https://redresscompliance.com/oracle-java-licensing-changes-explaned-free/) *(moved)* · [archive](https://web.archive.org/web/20230319174104/https://redresscompliance.com/oracle-java-licensing-changes-explaned-free/)    

Twitter  open sources recommandation algorithm     
* [https://www.infoq.com/news/2023/04/twitter-algorithm/](https://www.infoq.com/news/2023/04/twitter-algorithm/) · [archive](https://web.archive.org/web/20230417041253/https://www.infoq.com/news/2023/04/twitter-algorithm/)    
* [https://blog.twitter.com/en_us/topics/company/2023/a-new-era-of-transparency-for-twitter](https://blog.twitter.com/en_us/topics/company/2023/a-new-era-of-transparency-for-twitter) · [archive](https://web.archive.org/web/20231209163207/https://blog.twitter.com/en_us/topics/company/2023/a-new-era-of-transparency-for-twitter)    
* [https://github.com/twitter/the-algorithm](https://github.com/twitter/the-algorithm) · [archive](https://web.archive.org/web/20230417031213/https://github.com/twitter/the-algorithm)    

