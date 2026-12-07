---
layout: post
title: "Walk on the web flow 20180301"
date: 2018-03-01
tags : Git Jitpack Java9 Java10 Thread Lockfree Cliffclick Dataclasses Jvm Graal Metropolis Loom Panama Valhalla Java Amber Scalabilitylaw Spark Scalable Webflowwalk
---

## Architecture

Scalability Is Quantifiable: The Universal Scalability Law   
[https://www.usenix.org/conference/lisa17/conference-program/presentation/schwartz](https://www.usenix.org/conference/lisa17/conference-program/presentation/schwartz) · [archive](https://web.archive.org/web/20170821170117/https://www.usenix.org/conference/lisa17/conference-program/presentation/schwartz)
[https://www.usenix.org/sites/default/files/conference/protected-files/lisa17_slides_schwartz.pdf](https://www.usenix.org/sites/default/files/conference/protected-files/lisa17_slides_schwartz.pdf) · [archive](https://web.archive.org/web/20211001113727/https://www.usenix.org/sites/default/files/conference/protected-files/lisa17_slides_schwartz.pdf)

Data analysis with Spark   
[https://jobs.zalando.com/tech/blog/data-analysis-spark/index.html](https://jobs.zalando.com/tech/blog/data-analysis-spark/index.html) *(offline)* · [archive](https://web.archive.org/web/20191019122305/https://jobs.zalando.com/tech/blog/data-analysis-spark/index.html)

## Dev

Java evolution : Amber, Valhalla, Panama, Loom et Metropolis (le graal sur lequel quelques uns planchent)  
[https://fr.slideshare.net/stephanj/java-whats-next](https://fr.slideshare.net/stephanj/java-whats-next) · [archive](https://web.archive.org/web/20261207211416/https://fr.slideshare.net/stephanj/java-whats-next)

Amber et Data Classes  
* [https://www.youtube.com/watch?v=qul2B8iPC-o](https://www.youtube.com/watch?v=qul2B8iPC-o) · [archive](https://web.archive.org/web/20171111201641/https://www.youtube.com/watch?v=qul2B8iPC-o)
* [https://www.infoq.com/news/2018/02/data-classes-for-java](https://www.infoq.com/news/2018/02/data-classes-for-java) · [archive](https://web.archive.org/web/20180225234519/https://www.infoq.com/news/2018/02/data-classes-for-java)

Graal en fait c'est quoi   
* [https://zeroturnaround.com/rebellabs/graal-and-truffle-for-polyglot-languages-on-jvm/](https://zeroturnaround.com/rebellabs/graal-and-truffle-for-polyglot-languages-on-jvm/) *(moved)* · [archive](https://web.archive.org/web/20171206230538/https://zeroturnaround.com/rebellabs/graal-and-truffle-for-polyglot-languages-on-jvm/)
* [https://github.com/oracle/graal](https://github.com/oracle/graal) · [archive](https://web.archive.org/web/20180417180910/https://github.com/oracle/graal)
Graal accessible dès en Java 9   
* [https://twitter.com/christhalinger/status/921365220001492992](https://twitter.com/christhalinger/status/921365220001492992) *(offline, no archive)*

Retour d'expérience d'un développeur de (J)VM Cliff, de la complexité des choix   
* [https://www.youtube.com/watch?v=Hqw57GJSrac](https://www.youtube.com/watch?v=Hqw57GJSrac) · [archive](https://web.archive.org/web/20171105110148/https://www.youtube.com/watch?v=Hqw57GJSrac)
* [https://ia601208.us.archive.org/16/items/vmss16/click.pdf](https://ia601208.us.archive.org/16/items/vmss16/click.pdf) · [archive](https://web.archive.org/web/20190306133130/https://ia601208.us.archive.org/16/items/vmss16/click.pdf) 

Programmation LockFree  
[https://fr.slideshare.net/JeanPhilippeBEMPEL/lock-free-programming-pro-tips](https://fr.slideshare.net/JeanPhilippeBEMPEL/lock-free-programming-pro-tips) · [archive](https://web.archive.org/web/20161205182802/https://fr.slideshare.net/JeanPhilippeBEMPEL/lock-free-programming-pro-tips)

In JVM, internal thread  
[https://jakubstransky.com/2017/12/19/hotspot-jvm-internal-threads/](https://jakubstransky.com/2017/12/19/hotspot-jvm-internal-threads/) · [archive](https://web.archive.org/web/20180210181228/https://jakubstransky.com/2017/12/19/hotspot-jvm-internal-threads/)

Revue RC1 de Java 10   
[https://www.infoq.com/news/2018/02/first-look-jdk10-rc1](https://www.infoq.com/news/2018/02/first-look-jdk10-rc1) · [archive](https://web.archive.org/web/20180328191654/https://www.infoq.com/news/2018/02/first-look-jdk10-rc1)

Collections.compare:JDK, Eclipse, Guava, Apache   
[https://fr.slideshare.net/LeonardoDeMouraRocha/javaone-2017-collectionscomparejdk-eclipse-guava-apache-con1754](https://fr.slideshare.net/LeonardoDeMouraRocha/javaone-2017-collectionscomparejdk-eclipse-guava-apache-con1754) · [archive](https://web.archive.org/web/20230131022624/https://www.slideshare.net/LeonardoDeMouraRocha/javaone-2017-collectionscomparejdk-eclipse-guava-apache-con1754)
[https://www.youtube.com/watch?v=QwZF8xQHlxE](https://www.youtube.com/watch?v=QwZF8xQHlxE) · [archive](https://web.archive.org/web/20221225110344/https://www.youtube.com/watch?v=QwZF8xQHlxE)

## Tool

Easy to use package repository for Git   
[https://jitpack.io/](https://jitpack.io/) · [archive](https://web.archive.org/web/20180224043626/https://jitpack.io/)

Java Concurrency Tools for the JVM (exemple d'utilisation netty, voltdb)  
[https://github.com/JCTools/JCTools](https://github.com/JCTools/JCTools) · [archive](https://web.archive.org/web/20170930131626/https://github.com/JCTools/JCTools)

Some more Byteman example (pour faire du Java Tracing)   
[https://github.com/reta/spring-jpa-byteman](https://github.com/reta/spring-jpa-byteman) · [archive](https://web.archive.org/web/20170410085953/https://github.com/reta/spring-jpa-byteman)
[http://chalda.cz/presentations/byteman-workshop/slides.html](http://chalda.cz/presentations/byteman-workshop/slides.html) · [archive](https://web.archive.org/web/20190906043459/http://chalda.cz/presentations/byteman-workshop/slides.html)

## Various

Enjeu pour les jeunes générations, apprendre à coder sans écran   
[https://usbeketrica.com/article/c-est-l-histoire-de-jules-3-ans-qui-apprend-a-coder-sans-ecran](https://usbeketrica.com/article/c-est-l-histoire-de-jules-3-ans-qui-apprend-a-coder-sans-ecran) *(moved)* · [archive](https://web.archive.org/web/20180128054041/https://usbeketrica.com/article/c-est-l-histoire-de-jules-3-ans-qui-apprend-a-coder-sans-ecran)

Changement du train de livraison des jdk   
[https://dzone.com/articles/thinking-of-moving-to-jdk-9-next-year-think-again](https://dzone.com/articles/thinking-of-moving-to-jdk-9-next-year-think-again) · [archive](https://web.archive.org/web/20180228214542/https://dzone.com/articles/thinking-of-moving-to-jdk-9-next-year-think-again)
