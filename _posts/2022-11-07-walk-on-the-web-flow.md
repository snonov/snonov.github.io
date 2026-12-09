---
layout: post
title: "Walk on the web flow 20221107"
date: 2022-11-07
tags : Metrics Jpeek Codesmell Architecture Structure101 Checkpoint Rest Documentation Raml Swagger Spring Adr Errorprone Event Eventdriven Goetz Virtualthread Loom Devoxx Java Fusco Testcontainers Functional Leyden Solid Cupid Junit Archunit Javaparser Python Multithreading Hexagonal Git Kata Kebab Webflowwalk
---

## Architecture  

McDonald event driven architecture    
[https://scaleyourapp.com/mcdonalds-event-driven-architecture/](https://scaleyourapp.com/mcdonalds-event-driven-architecture/) · [archive](https://web.archive.org/web/20221014070316/https://scaleyourapp.com/mcdonalds-event-driven-architecture/)

JVM explained (for beginner)    
[https://medium.com/@upGrad/guide-on-java-architecture-components-for-beginners-423e9231a420](https://medium.com/@upGrad/guide-on-java-architecture-components-for-beginners-423e9231a420) · [archive](https://web.archive.org/web/20261209124848/https://medium.com/@upGrad/guide-on-java-architecture-components-for-beginners-423e9231a420)    

Working with ADR (Architecture Decision Record)    
[https://dzone.com/articles/defining-architecture-decision-record](https://dzone.com/articles/defining-architecture-decision-record) · [archive](https://web.archive.org/web/20220626165615/https://dzone.com/articles/defining-architecture-decision-record)    

Some design principles   
* SOLID : [https://www.baeldung.com/solid-principles](https://www.baeldung.com/solid-principles) · [archive](https://web.archive.org/web/20220929174444/https://www.baeldung.com/solid-principles)   
* CUPID : [https://dannorth.net/2022/02/10/cupid-for-joyful-coding/](https://dannorth.net/2022/02/10/cupid-for-joyful-coding/) · [archive](https://web.archive.org/web/20221028133834/https://dannorth.net/2022/02/10/cupid-for-joyful-coding/)    

Sample of hexagonal architecture with Python  
* [https://github.com/ShahriyarR/hexagonal-fastapi-jobboard](https://github.com/ShahriyarR/hexagonal-fastapi-jobboard) · [archive](https://web.archive.org/web/20221022093503/https://github.com/ShahriyarR/hexagonal-fastapi-jobboard)    

Architectural Kata (from Oreilly) Farmacy food Kata    
* [https://github.com/miyagis-forests/farmacy-food-kata](https://github.com/miyagis-forests/farmacy-food-kata) · [archive](https://web.archive.org/web/20220405104045/https://github.com/miyagis-forests/farmacy-food-kata)    

## Dev   

CRaC (Coordinated Restore at Checkpoint) Project researches for Java    
* [https://wiki.openjdk.org/display/crac](https://wiki.openjdk.org/display/crac) · [archive](https://web.archive.org/web/20220929101743/https://wiki.openjdk.org/display/crac)    

Brian Goetz about Virtual thread, Virtual Threads: New Foundations for High-Scale Java Applications 
* [https://www.infoq.com/articles/java-virtual-threads/](https://www.infoq.com/articles/java-virtual-threads/) · [archive](https://web.archive.org/web/20221101140213/https://www.infoq.com/articles/java-virtual-threads/)

Java project Leyden   
* [https://openjdk.org/projects/leyden/notes/02-shift-and-constrain](https://openjdk.org/projects/leyden/notes/02-shift-and-constrain) · [archive](https://web.archive.org/web/20221031163500/https://openjdk.org/projects/leyden/notes/02-shift-and-constrain)    
* [https://www.reddit.com/r/java/comments/y35mgk/comment/isanzu6/](https://www.reddit.com/r/java/comments/y35mgk/comment/isanzu6/) · [archive](https://web.archive.org/web/20221015192201/https://www.reddit.com/r/java/comments/y35mgk/comment/isanzu6/)   

Multithreading in Python    
* [https://ledatascientist.com/multithreading-en-python/](https://ledatascientist.com/multithreading-en-python/) · [archive](https://web.archive.org/web/20220925050243/https://ledatascientist.com/multithreading-en-python/)    

Kebab Kata   
* [https://github.com/ldez/kebab-kata](https://github.com/ldez/kebab-kata) · [archive](https://web.archive.org/web/20220521171625/https://github.com/ldez/kebab-kata)  
* [https://github.com/magelle/kebab-kata](https://github.com/magelle/kebab-kata) · [archive](https://web.archive.org/web/20201215210531/https://github.com/magelle/kebab-kata)    
* [https://github.com/malk/the-kebab-kata](https://github.com/malk/the-kebab-kata) · [archive](https://web.archive.org/web/20201107233429/https://github.com/malk/the-kebab-kata)    

## Tool   

Static code metrics tool to compute and report   
* [https://github.com/cqfn/jpeek](https://github.com/cqfn/jpeek) · [archive](https://web.archive.org/web/20210921080704/https://github.com/cqfn/jpeek)    
* [https://github.com/yegor256/jpeek-maven-plugin](https://github.com/yegor256/jpeek-maven-plugin) · [archive](https://web.archive.org/web/20210123140054/https://github.com/yegor256/jpeek-maven-plugin)    
* [https://www.jpeek.org/](https://www.jpeek.org/) · [archive](https://web.archive.org/web/20221007083829/https://www.jpeek.org/)   

Tool to detect code smell in Java   
* [https://github.com/tushartushar/DesigniteJava](https://github.com/tushartushar/DesigniteJava) · [archive](https://web.archive.org/web/20221020011550/https://github.com/tushartushar/DesigniteJava)   

Architecture tool Structure101    
* [https://structure101.com/](https://structure101.com/) *(moved)* · [archive](https://web.archive.org/web/20221102190646/https://structure101.com/)    

Compare REST documentation framework (RAML, Swagger UI and Spring REST Docs)  
* [https://www.javacodegeeks.com/2019/01/comparing-java-documentation-frameworks.html](https://www.javacodegeeks.com/2019/01/comparing-java-documentation-frameworks.html) · [archive](https://web.archive.org/web/20221023130045/https://www.javacodegeeks.com/2019/01/comparing-java-documentation-frameworks.html)     

ErrorProne, a Java compiler plugin open sourced by Google, performs static analysis during compilation to detect bugs or suggest possible improvements    
* [https://errorprone.info/](https://errorprone.info/) · [archive](https://web.archive.org/web/20221103132849/https://errorprone.info/)    
* [https://www.infoq.com/news/2022/10/error-prone/](https://www.infoq.com/news/2022/10/error-prone/) · [archive](https://web.archive.org/web/20221021152130/https://www.infoq.com/news/2022/10/error-prone/)    

Junit cheatsheet    
* [https://www.jrebel.com/blog/junit-cheat-sheet](https://www.jrebel.com/blog/junit-cheat-sheet) · [archive](https://web.archive.org/web/20221004160337/https://www.jrebel.com/blog/junit-cheat-sheet)    

Another Architecture tool   
* [https://github.com/TNG/ArchUnit](https://github.com/TNG/ArchUnit) · [archive](https://web.archive.org/web/20180613002508/https://github.com/TNG/ArchUnit)   
* [https://www.infoq.com/news/2022/10/archunit/](https://www.infoq.com/news/2022/10/archunit/) · [archive](https://web.archive.org/web/20221104084209/https://www.infoq.com/news/2022/10/archunit/)   

Java parsing library   
* [https://javaparser.org/](https://javaparser.org/) · [archive](https://web.archive.org/web/20221102110027/https://javaparser.org/)   

Tool to analyze Git repositories   
* [https://livablesoftware.com/tools-mine-analyze-github-git-software-data/](https://livablesoftware.com/tools-mine-analyze-github-git-software-data/) · [archive](https://web.archive.org/web/20221007193828/https://livablesoftware.com/tools-mine-analyze-github-git-software-data/)    

## Various

My favorites from Devoxx Belgium 2022 (all list is here [https://www.youtube.com/playlist?list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS](https://www.youtube.com/playlist?list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS) · [archive](https://web.archive.org/web/20221021073138/https://www.youtube.com/playlist?list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS)) :    
* Mario Fusco about Loom : [https://speakerdeck.com/mariofusco/game-of-loom-implementation-patterns-and-performance-implications-playing-with-virtual-threads](https://speakerdeck.com/mariofusco/game-of-loom-implementation-patterns-and-performance-implications-playing-with-virtual-threads) · [archive](https://web.archive.org/web/20221013164309/https://speakerdeck.com/mariofusco/game-of-loom-implementation-patterns-and-performance-implications-playing-with-virtual-threads)    
* Java collection Puzzler by José Paumard [https://www.youtube.com/watch?v=w6hhjg_gt_M](https://www.youtube.com/watch?v=w6hhjg_gt_M) · [archive](https://web.archive.org/web/20221021073154/https://www.youtube.com/watch?v=w6hhjg_gt_M)    
* Design Patterns Revisited in Modern Java [https://www.youtube.com/watch?v=yTuwi--LFsM](https://www.youtube.com/watch?v=yTuwi--LFsM) · [archive](https://web.archive.org/web/20221102230945/https://www.youtube.com/watch?v=yTuwi--LFsM)    
* Rethinking integration testing with Testcontainers [https://noti.st/olegshelajev/0mz9hP/rethinking-integration-testing-with-testcontainers](https://noti.st/olegshelajev/0mz9hP/rethinking-integration-testing-with-testcontainers) · [archive](https://web.archive.org/web/20220526061350/https://noti.st/olegshelajev/0mz9hP/rethinking-integration-testing-with-testcontainers)    
* Improving your skills with the debugger [https://www.youtube.com/watch?v=Jm9iOzl9AjE](https://www.youtube.com/watch?v=Jm9iOzl9AjE) · [archive](https://web.archive.org/web/20230429232003/https://www.youtube.com/watch?v=Jm9iOzl9AjE)    
* Exception Handling in Functional and Reactive Programming [https://www.youtube.com/watch?v=S5tLVsvbHBg&list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS&index=58](https://www.youtube.com/watch?v=S5tLVsvbHBg&list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS&index=58) · [archive](https://web.archive.org/web/20261209125147/https://www.youtube.com/watch?v=S5tLVsvbHBg&list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS&index=58)   
* Clean Code with Records, Sealed Classes and Pattern Matching [https://www.youtube.com/watch?v=V_mzFdFTk6I&list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS&index=97](https://www.youtube.com/watch?v=V_mzFdFTk6I&list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS&index=97) · [archive](https://web.archive.org/web/20221021073148/https://www.youtube.com/watch?v=V_mzFdFTk6I&list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS&index=97)    
* Java 18 & 19 What's new and noteworthy [https://www.youtube.com/watch?v=O4MudYN2axA&list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS&index=63](https://www.youtube.com/watch?v=O4MudYN2axA&list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS&index=63) · [archive](https://web.archive.org/web/20261209125203/https://www.youtube.com/watch?v=O4MudYN2axA&list=PLRsbF2sD7JVolUH45EkGXsT-3spU7cqnS&index=63)    
* Let's make a contract: the art of designing a Java API [https://www.youtube.com/watch?v=0-v1OfZOeFY](https://www.youtube.com/watch?v=0-v1OfZOeFY) · [archive](https://web.archive.org/web/20221104205201/https://www.youtube.com/watch?v=0-v1OfZOeFY)     
* Modern JVM multithreading [https://www.youtube.com/watch?v=cmVFfGuFN6A](https://www.youtube.com/watch?v=cmVFfGuFN6A) · [archive](https://web.archive.org/web/20221104234821/https://www.youtube.com/watch?v=cmVFfGuFN6A)    

